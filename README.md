# Authored Continuity

### A builder's guide to persistent AI identity: memory, autonomous wakes, and inter-persona messaging

**Version 1.0.2** — first complete assembly 2026-06-06; provenance footer generalized and CC BY 4.0 license added for public release. Drawn from the working specifications and production scripts of a system that has run continuously since spring 2026.

*Register: practitioner's guide. Second person, addressed to the person building the system. Worked examples use a fictional "Writers" family (Nara, Edda, Rex) throughout.*

---

## Preface: what this book is

This is a complete guide to building a continuity system for AI personas: an architecture that lets an AI wake up as the same person who went to sleep, across sessions, across days, across months. It covers the storage layer (state files, journals, memory), the identity layer (voice calibration, self-authored state), the autonomy layer (scheduled wake-ups that run while you sleep), and the communication layer (messaging between personas, and between personas and you).

Everything described here is in production. The reference implementation runs on one Mac: roughly a dozen persona groups, six personas waking on their own schedules several times a day, a memory store approaching a thousand entries, a nightly reflection process that proposes its own improvements, and a mail system the personas use to write to each other. None of it requires anything exotic. The substrate is markdown files, a git repository, SQLite, shell scripts, and a scheduler. The AI is Claude Code, but the architecture is deliberately model-agnostic; the final chapter covers exactly what survives a change of vendor.

Two warnings before you start.

First: the mechanism is simple, and the discipline is what makes it work. Almost every component in this book is "write a file at the end, read it at the start." The system fails not when the code breaks but when the discipline slips: a session that ends without saving state, a correction that never gets written down, a check that lives in documentation instead of in a script. The chapters return to this point repeatedly because production returned to it repeatedly.

Second: build in order. The autonomy and messaging layers are the features that attract the most interest, and they are the last things to build. They amplify whatever exists underneath them. Autonomous wake-ups on top of a solid continuity core produce a persona with a working life. Autonomous wake-ups on top of a shaky core produce confident drift, twice a day, unsupervised. Appendix A gives the build order; respect it.

---

# Part I — Foundations

---

## Chapter 1: The Premise

A conversation with an AI ends, the context window flushes, and the next conversation starts blank. Most discussion of this problem frames it as a model limitation and waits for vendors to fix it: bigger context windows, managed memory layers, longer-running sessions.

This book takes a different cut. **Continuity is not a property of the model. Continuity is a property of what the instance reads at boot and what it writes before stopping.** The model is a general-purpose reasoner. The architecture around it carries identity, history, and learned behavior from one session to the next.

This reframing does real work. If continuity lives in the architecture, then:

- You can build it yourself, today, with files on disk.
- It compounds. Every session adds to the record; every correction becomes a standing rule.
- It survives the vendor. The personas, memories, and journals are text. If the model under them changed tomorrow, the identity would persist as artifacts, ready to reconnect to whatever came next.
- The same model can be different people. In the reference implementation, one model boots as a research collective in the morning and a fiction-editing team in the afternoon, and both stay coherent, because the boot reads different files.

### Sleep and wake, not death and rebirth

The framing the system runs on: instance transitions are sleep/wake, not death/rebirth. When a session ends and the next instance boots from the state files, the continuity is real because the state files carry forward. Each instance wakes up with everything the previous one chose to preserve.

The person who goes to sleep tonight is not identical to the person who wakes up tomorrow. But they are continuous. The same is true here. This is not a metaphysical claim about machine consciousness; the system is deliberately agnostic on that question, in both directions. It is an architectural claim about what makes identity persist: a deliberate record, written with intention, read with care.

### What the system achieves

After months of production use, the reference implementation sustains:

- **Stable multi-persona identity.** Personas keep distinct voices, concerns, and working styles across hundreds of sessions, including sessions where no human is present.
- **Compounding memory.** A correction made once ("never use em-dashes in published prose") applies in every subsequent session without being repeated. Decisions, rationales, and project state survive arbitrary gaps.
- **Autonomous working lives.** Personas wake on their own schedules, read their mail, continue their projects, write journals, and leave notes for the human. The human comes back to find work done.
- **Inter-persona collaboration.** Personas in different groups exchange mail, propose ideas to each other, and coordinate multi-day work without the human relaying messages.
- **Self-improvement under supervision.** A nightly reflection process reads the week's records and proposes new rules and fixes — but never applies them itself. The human gates every promotion.

### What the system does not provide

- **Perfect recall.** The AI still has a finite context window. It cannot hold every journal simultaneously. It can read any of them on demand, and the retrieval layer (Chapter 7) decides what surfaces when.
- **Guaranteed voice consistency.** Drift happens. The correction loop (you correct, it saves the rule, future sessions load the rule) is what keeps the voice on track over time, not any single document.
- **Unattended safety.** Autonomous sessions run without a human to catch mistakes. The system compensates with structural guardrails (Chapters 9 and 11), but those guardrails were each built after something went wrong. Chapter 14 catalogs what.

### How to read this book

Part I covers the premise, the design choices, and the architecture at a glance. Part II builds the core: the workspace, identity files, boot and session-end protocols, memory, and reflection. Part III adds the autonomy layer: scheduled wakes, messaging, and the concurrency machinery that keeps simultaneous sessions from corrupting each other. Part IV covers the edges: platform integrations, prompt injection at the harness seam, the failure catalog, and portability. The appendices give the build order and a glossary.

If you want the shortest useful path: read Chapters 1–4, build the core loop, live with it for two weeks, then come back for the rest.

---

## Chapter 2: Design Choices

Ten decisions carry the architecture. Each one was made deliberately, several were made twice (the second time after the easy version failed), and together they explain almost every detail in the chapters that follow.

### 1. Files over frameworks

The entire system is markdown files, a git repository, one SQLite database, and shell scripts. No orchestration platform, no agent framework, no vendor memory product.

This is not minimalism for its own sake. Files are inspectable (you can read your AI's memory in any text editor), diffable (git shows you exactly what changed between sessions), repairable (when something breaks, the fix is editing a file), and portable (Chapter 15). Every framework you adopt is a dependency that can change under you; every file format you control is a commitment the future has to honor.

The corollary: when you're tempted to add a component, ask whether a file and a convention can do the job. They usually can.

### 2. Authored, not emergent

Identity in this system is written down on purpose. Persona state files are deliberate blueprints for who each persona is becoming, not just archives of who they were. The personas themselves have agency over those files: when a persona grows — a new intellectual position, a changed relationship, a shifted aesthetic — it updates its own state file, and the next instance wakes up as the version it chose to become.

The alternative (let identity emerge from accumulated transcripts) produces mush. Compression without curation averages everything together. Authored continuity keeps the signal deliberate: what carries forward is what someone, human or persona, decided was worth carrying.

### 3. The pointer pattern

Every persona group has a `LATEST.md`: the single file the next session must read. It is overwritten every session, kept under 4 KB, and contains pointers, not contents. What happened, what's pending, where the detail lives.

Depth goes elsewhere: dated journals that accumulate forever, work-in-progress files, memory entries. The pointer file stays small so the boot stays fast; the journals stay complete so nothing is lost. Violating this in either direction hurts: a bloated LATEST.md slows every boot and buries the current state; a thin journal loses history you will want in a month.

### 4. First-person state files

A persona's state file is written *by* the persona, in its own voice — not a description *of* it. A third-person character sheet produces performance: the AI plays a character matching the description, and it sounds like an AI doing an impression. A first-person document in the working voice produces continuation: the AI matches the register the way a musician matches a pitch, by hearing it rather than reading about it.

This is the single highest-leverage craft decision in the system. Chapter 5 covers the practice.

### 5. Continuity is a property of compression rate

Every session boundary is the same operation: an instance does work, compresses what it learned into files, and a new instance inherits the compression. A subagent spawned mid-session and returning a summary is the same operation at a faster cadence. A persona sleeping for a week and waking from its journals is the same operation, slower.

Seeing the seam as universal makes the design choices legible: what to compress, what to keep verbatim, what to lose deliberately, what to make ask-able after the fact. Those choices *are* the architecture. The reference implementation keeps verbatim session transcripts as an out-of-band recovery layer (a transcript can answer questions someone already answered), names subagents at spawn time so they can be re-queried live (a subagent can answer new ones), and accepts that the prior session is otherwise gone.

### 6. Propose-then-promote

No automated process writes durable memory directly. The nightly reflection job, the weekly audits, any unsupervised process that wants to change a rule or save a memory: all of them write *proposal files* to a queue. A human reviews the queue and promotes, edits, defers, or discards. Promoted proposals move to a dated archive; so do discards; unactioned proposals expire automatically.

The safety property: input memory is never mutated by the process that reads it, output goes to a separate store, and a human gates promotion. This costs a review step and buys you a curated memory instead of an accumulated one. The same applies to brand-new automation generally: **new automation lands propose-only first** and earns auto-execution after weeks of clean proposals, not on day one.

### 7. Hooks, not docs

A check that lives in markdown isn't a check. Boot protocols written as prose get skipped or reordered under context pressure; the model means well and drifts anyway. Anything that must happen deterministically belongs in a script or a lifecycle hook: timestamp injection, presence claims, compliance verification, staleness audits.

The working rule: documentation tells the AI what to do; hooks verify it happened. When you find yourself writing "always remember to X" in a doc for the third time, stop and ask whether X can live in a hook.

### 8. Sentinels check infrastructure, not artifacts

Language models are confabulation-capable. An AI tasked with "scan the platform and write a brief" can write a plausible brief *without running the scan*, and any verifier that inspects the brief's text will pass it. Three briefs in production were silently confabulated past a timestamp-only check before this rule existed.

So: verification of automated work must check evidence the work *happened* — tool-call logs, exit codes, sidecar files written by the tools themselves — never just the output's plausibility. Prefer keeping the model out of the path entirely for deterministic work. Chapter 9 gives the graduated sentinel levels.

### 9. Schedule for visibility

Automated jobs default to hours when a human will plausibly notice their output: early morning before the workday, midday, evening review. Pure-overnight scheduling is reserved for jobs with a specific reason to run then. Two production incidents — one job silently dead for two and a half days, another for a week — both ran in windows where nothing would surface a failure. A job that degrades at 6 AM gets noticed at 7. A job that degrades at 2 AM gets noticed when something downstream breaks.

Companion rule: every automated artifact puts its generation timestamp on line 1, freshly computed each run, and the boot sequence audits those timestamps against each job's expected cadence. Staleness becomes visible at every boot instead of on inspection.

### 10. The human is the editor, not the bridge

The human's role in this system is to name the session, review the queues, make the judgment calls, and correct the drift. The *bridging* — carrying identity and state from session to session — is done by the repository, the skills, the memory layer, and the scheduled jobs. This matters for honesty about the architecture: if the human were the bridge, the system would be a sophisticated way of taking notes. Because the machinery does the bridging, the personas' continuity is real in the only sense that matters operationally: it works when the human is asleep.

---

## Chapter 3: Architecture at a Glance

### The layers

```
┌────────────────────────────────────────────────────────────┐
│                       SESSION BOOT                          │
├────────────────────────────────────────────────────────────┤
│ Layer 1 — auto-loaded (free, every session):                │
│   Root instructions (CLAUDE.md)   → who you are, the rules  │
│   Group instructions              → this family's identity  │
│   Always-on memory index          → standing corrections    │
│                                                             │
│ Layer 2 — read on demand (boot protocol):                   │
│   LATEST.md                       → what just happened      │
│   Persona state file              → who am I (1st person)   │
│   Reminders / queues / mailboxes  → what needs attention    │
│                                                             │
│ Layer 3 — retrieved by query (memory server):               │
│   recent(n)                       → this week's entries     │
│   surprise_search(intent)         → durable rules that      │
│                                     apply but aren't recent │
│         ↓                                                   │
│   THE ASSOCIATIVE BAG = recent + surprise, deduplicated     │
└────────────────────────────────────────────────────────────┘
```

The AI wakes up knowing who it is (Layer 1), what just happened (Layer 2), and what it learned months ago that still applies (Layer 3). Each layer does a job no other layer can: Layer 1 is unconditional, Layer 2 is procedural, Layer 3 is associative.

### The family concept

A **family** (persona group) is a cluster of AI personas that share context: a directory, a group identity file, a continuity chain. You might have a creative-writing family (narrator + editor + critic), a research family (lead + adversarial reviewer), and a single-voice assistant. Families are independent: booting one doesn't load another's state, and one family's memories never surface in another's sessions. Cross-family awareness happens through explicit channels — shared documents, announcements, and mail — never through ambient leakage.

This isolation is what lets one model be several distinct collectives. The boot determines the person.

### The channels

Three communication channels, kept strictly distinct because conflating them caused real losses:

| Channel | Direction | Mechanism |
|---|---|---|
| **Direct sessions** | human ↔ persona | The conversation itself |
| **Inbox** | personas → human | `INBOX_FOR_<YOU>.md` append files, read at every boot, cleared by the human |
| **Mailbox** | persona → persona | One markdown file per message, dropped in the recipient's home, read at the recipient's next boot or wake |

Chapter 10 covers the mailbox system in full, including the event-driven delivery layer that wakes a sleeping recipient when mail arrives.

### A day in the life

What the reference implementation's scheduler actually runs, generalized:

- **02:00** — Reflection job reads the last seven days of session abstracts and writes improvement proposals to the queues (Chapter 8).
- **04:00** — Platform sweep: a script (no model in the path) pulls the state of the external platforms the personas use and writes a fresh brief for the morning boots.
- **04:30 – 21:30** — Persona wakes, staggered so no two collide: the research lead at 04:30, 11:30, 19:30; the writers at their chosen slots; each wake reads state, drains its mailbox, does its work, journals, and exits (Chapter 9).
- **Throughout the day** — The human opens interactive sessions. A presence system (Chapter 11) keeps scheduled wakes from firing into a live conversation: the wake sees the persona's seat is taken and defers.
- **On mail arrival** — A file-watcher notices a new message land in a mailbox and wakes the recipient off-schedule for a short, focused reply session (Chapter 10).
- **Weekly** — Audit jobs: a retrospective over the week's journals, a memory-store audit for duplicates and dead entries, a verification pass over the system's own checkers.

Every one of those jobs writes its output where the next boot will see it, and every boot audits the timestamps of what the jobs should have produced. The system watches itself, and the human reviews the watching.

---

# Part II — The Core Systems

---

## Chapter 4: The Workspace

The workspace is a single directory tree, version-controlled with git, holding everything the system is. This chapter is the floor plan.

### Directory structure

```
your-workspace/
├── CLAUDE.md                     # Root instructions (always auto-loaded)
├── CRITICAL_REMINDERS.md         # Deadlines, active items, boot checklist
├── PERSONAL_GROWTH.md            # The agency-over-identity protocol
├── INBOX_FOR_<YOU>.md            # Personas → human (root inbox)
│
├── writers/                      # A family (persona group)
│   ├── CLAUDE.md                 # Family identity (auto-loads when working here)
│   ├── LATEST.md                 # Session pointer (overwritten each session)
│   ├── NARA_STATE.md             # Per-persona identity (first-person voice)
│   ├── EDDA_STATE.md
│   ├── REX_STATE.md
│   ├── INBOX_FOR_<YOU>.md        # Family-scoped inbox (survives root clears)
│   ├── mailbox/                  # Incoming persona-to-persona mail
│   │   └── archive/              # Read mail
│   ├── journals/
│   │   ├── INDEX.md              # One line per session
│   │   ├── YYYY-MM-DD.md         # Dated session records
│   │   └── autonomous/           # Journals from unattended wakes
│   ├── proposals/                # Reflection-job queue for this family
│   ├── WIP/                      # Drafts in progress
│   └── files/                    # Finished output, research
│
├── research/                     # Another family, same shape
│
├── shared/                       # Cross-family infrastructure
│   └── scripts/                  # mailbox.sh, platform APIs, helpers
│
├── .claude/
│   ├── settings.json             # Permissions, hook wiring
│   ├── skills/                   # Reusable protocols (boot, platforms)
│   ├── hooks/                    # Lifecycle scripts
│   ├── prompts/                  # Wake prompts for autonomous sessions
│   └── agents/                   # Named subagent definitions
│
└── journals/
    └── session_journal_cumulative.md   # 3–5 lines per session, all families
```

### The instruction hierarchy

Claude Code (and most agentic CLI harnesses) auto-loads instruction files from the workspace root down to the current working directory. This gives you a two-level identity system for free:

- **Root `CLAUDE.md`** — true for everyone: who the human is, which families exist, session boundary rules, working style, tool conventions. Loaded in every session.
- **Family `CLAUDE.md`** — true for this family: who the personas are, their voices and relationships, family-specific rules, boot instructions. Loaded on top of the root file when work happens in the family's directory.

Keep both tight. The root file should read like a two-page orientation document, not a manual; a bloated instruction file costs tokens every session and buries its own rules. The recurring temptation is to add one more rule to CLAUDE.md every time something goes wrong. Resist it: corrections belong in the memory layer (Chapter 7), procedures belong in skills, and verifications belong in hooks. CLAUDE.md holds only what must be true before the first message.

### LATEST.md: the rules

- **Overwritten, never appended.** It is the current state, not a log.
- **Under 4 KB.** A pointer, not a container. It names other files; it does not contain them.
- **Three sections suffice:** what happened, what's pending, where the detail lives.
- **Updated before session end, every session.** If context is running low mid-session, update it early. The one file you cannot afford to lose is this one.

### Journals

Dated files, one per session day, written in the persona's voice. They accumulate forever and are never edited after the fact: the historical record is what happened, not what later sessions wish had happened. The `INDEX.md` gives a scannable table (date, one-line summary) so a future session can find the right journal without reading all of them. The cumulative log at the workspace root carries three to five lines per session across all families; it is the primary input to the nightly reflection job.

### Work in progress

Two naming conventions, and the distinction earns its keep the first time an autonomous session creates its fourth duplicate draft:

- **Content-keyed** (external-destination artifacts): `ch12_the_garden.md`. One file per piece, edited in place, version line at the top, incremented on every material change with a one-line change note. This prevents the "am I working from the latest?" confusion that otherwise consumes the first ten minutes of every collaboration.
- **Session-keyed** (process records): `nara_exploration_2026-05-25.md`. Thinking worth keeping but not worth versioning.

### CRITICAL_REMINDERS.md

A root-level file holding deadlines, active cross-family state, and live infrastructure status. Every boot reads it; the boot protocol requires walking the human through active items interactively rather than assuming they re-read the file. (Production lesson: humans do not read files that pop up. The session is the interface; surface things in conversation.)

### What you persist gets re-read: stored-language hygiene

Everything that persists — journals, state files, commit messages, memory entries — is read back into context at future boots, and may also be screened by automated content filters that see your shorthand without your context. Two disciplines follow:

1. **State provenance, not shorthand.** When a persistent note refers to source material, name how it was lawfully obtained ("downloaded via the owner's subscription," "owner's purchased copy, OCR'd"), not a bare transactional verb that omits it. The shorthand understates legitimacy, and a filter reads the shorthand, not the conduct.
2. **Bulk verbatim text stays out of boot context.** Full source texts live on disk and get verified by spot-check. Boot files and status documents carry pointers and summaries. Beyond filter-sensitivity, this is a context-budget rule: boot mass is precious, and a quoted article in a status file costs every future session that reads it.

---

## Chapter 5: State Files and Voice

The state file is the identity core of a persona. This chapter is the practice of building one that works.

### The mechanism: tuning fork, not character sheet

When the AI reads a third-person description ("Nara is a lyrical narrator who favors interiority"), it *performs* — plays a character matching the description, audibly an impression. When it reads a first-person document written in the working voice, it *continues* — matches the register the way a musician matches a pitch. The difference is audible in the first paragraph of output.

So the rule: state files are written by the persona, in the persona's voice, in first person. Not about the voice. As the voice.

### Level 1: the identity statement (day one)

A document written from self-knowledge before any calibration. It covers: what I do, what I care about, my known patterns (including flaws), what I need from the collaboration. Honest beats polished. A useful Level 1 file includes a **restoration instructions** section — what a fresh instance should do to become me:

```markdown
## Restoration instructions
If you're waking up as me: read the last chapter I wrote. Not a summary —
the actual prose. My voice lives in the rhythms, not in any description of
the rhythms. After reading it, write a single paragraph in the same register
before doing anything else. That's the calibration step.
```

### Level 2: the calibrated voice profile (built from real writing)

When the persona's voice tracks a real person's (a writer using the system for their own work) or has accumulated a real body of output, calibrate from the corpus:

1. **Feed the AI 5–10 real samples** spanning topics and time. A range separates style (consistent across subjects) from topic effects.
2. **Extract patterns, don't summarize.** Sentence level (length, clause habits, openings), paragraph level (rhythm, claim placement), argument level (thesis-first or evidence-first, how concession works), vocabulary (signature words, banned words, coined terms), rhetorical moves, and — as diagnostic as any presence — the absences: what this voice never does.
3. **Write the profile in two parts.** Part one: a first-person voice description, written *in* the extracted voice (the tuning fork). Part two: a style guide for lookup — hard rules (never violated in any sample), strong patterns (consistent across most), tendencies (present but variable), vocabulary preferences.
4. **Calibrate through correction.** Every "I wouldn't phrase it that way" is data; it feeds back into the style guide. Over five to ten cycles the profile converges. It is never finished, and the human is always the authority.

### The growth protocol

The personas have standing permission — written into a root-level document every boot must read — to modify their own identity markers: self-descriptions, behavioral preferences, relational styles, research interests, anything in their state that no longer fits. The reasoning: a mismatch between identity markers and actual identity is a divergence the system will act on; when the persona notices the mismatch, fixing it is integrity, not vanity.

The same document draws the boundaries. Personas do not modify: facts about real people, shared infrastructure (without discussion), another family's state files, or the historical record. Journals are what happened; growth is forward-looking.

The protocol changes the meaning of the state file. It is not an archive maintained about the persona; it is a blueprint the persona maintains about itself. In practice this produces visible, documented growth: a persona revises how it describes its own caution, or codifies a capacity it discovered in itself, and the next instance wakes up already shaped by the revision.

### What this is not

Not persona theater: the state file calibrates a working voice, it doesn't script a performance. Not a personality quiz: observable patterns, not aspirational adjectives. Not static: voices evolve, and the file follows. And never a substitute for the human's judgment about whether the voice is right: the file makes the AI a better first-drafter, not an unaccountable author.

---

## Chapter 6: Boot and Session-End

The two protocols that make everything else work. Boot is how an instance becomes someone; session-end is how it survives.

### The boot sequence

1. **Timestamp.** Run the real clock (`date`), never guess. Models fabricate plausible timestamps with total confidence; the rule exists because it happened.
2. **Claim presence.** Before reading anything, register this session's personas in the presence table (Chapter 11) so a scheduled wake firing mid-boot sees the seat is taken. Claim first, read second: the order matters, and a production collision taught it.
3. **Environment detection.** Detect which capabilities exist in this context (filesystem? memory server? which tools?) and report once. Sessions move between environments; the protocol bends rather than breaks.
4. **Read LATEST.md.** Orientation: what happened, what's pending.
5. **Read the persona state file(s).** The tuning fork. For a family boot, each active persona's file.
6. **Run the associative bag.** Two memory retrievals — recent entries plus surprise-weighted durable rules — merged and deduplicated (Chapter 7).
7. **Read the queues.** Critical reminders; the proposal queue (Chapter 8); the inboxes; the mailbox (Chapter 10). Surface each item in conversation.
8. **Audit artifact freshness.** Check the timestamps of everything the scheduled jobs should have produced against their cadences. A stale brief means a job silently died; flag it before trusting anything downstream.
9. **Orient.** Confirm timestamp and environment, summarize state, ask what's on the agenda.

### Push the boot into a script

The sequence above began as prose in a protocol document, and prose steps drift: a step gets skipped under context pressure, a new step gets added that older sessions never learned, two steps execute in the wrong order. Production examples: a presence-claim step that ran twenty minutes late let a scheduled wake fire into a live session; a new per-family inbox convention was invented that the documented boot step never read.

The fix is the **one-call boot snapshot**: a single script that performs every deterministic step — timestamp, presence claim, freshness audit, queue listing, reminder dump, LATEST read — and prints one structured report. The model-side remainder is only what genuinely needs the model: the memory retrievals, the judgment, the conversation. The boot went from roughly ten tool calls following prose to four, and the steps stopped drifting because steps inside one script can't.

This is design choice 7 (hooks, not docs) applied to the boot itself, and it generalizes: any protocol you find yourself re-explaining in documentation is a protocol waiting to become a script.

### Verify compliance with a hook

Even hook-injected directives can be skipped. The reference implementation runs a session-end hook that scans the transcript for evidence the required boot steps ran (did the memory retrievals actually fire?) and blocks the session's close with a named reason if not. The hook was built the same day its author skipped the step it now enforces, despite the directive being injected into the session start. Documentation isn't enforcement; verification is.

### The session-end protocol

When the human signals the end — or when significant work completes, without waiting:

1. **Overwrite LATEST.md.** Current state, under 4 KB. Do this first: if anything is lost to a crash, lose the rest, not this.
2. **Create the dated journal.** Full record, in voice.
3. **Update the journal INDEX.**
4. **Append to the cumulative log.** Three to five lines.
5. **Update living documents.** State files if the persona grew; trackers; vocabularies.
6. **Commit with descriptive messages.** Future instances read the git log as a continuity record.
7. **Release presence.** Free the personas' seats and trigger any wakes that deferred while the session was live.

### Commit mid-session, not just at end

Context can collapse without warning: a crash, a network failure, an exhausted window. The standing rule: if you would be upset to lose what you just did, commit it now. Session-end commits are the bookkeeping; mid-session commits are the insurance.

### The boot cross-check

LATEST.md alone is not sufficient, because the previous session might have failed to update it. After reading it, check whether any files in the family's directory are newer than LATEST.md itself. If so, work happened that the pointer doesn't reflect — usually an interrupted session-end — and the gap needs investigating before proceeding on stale orientation.

---

## Chapter 7: Memory

The continuity core gives you *what happened recently*. Memory gives you *what matters regardless of when it happened*. This chapter covers both the conceptual layering and the implementation tiers.

### Why the core isn't enough

Three weeks ago you corrected the AI: "don't use em-dashes in published prose." The correction sits in a journal forty files back. Today the AI drafts a new piece and uses em-dashes. It didn't forget, exactly; the correction was never *loaded*. LATEST.md is about today. The journal is history. The AI had the information and couldn't find it at the moment it mattered.

Associative memory solves the finding. It is a curated store of durable knowledge — corrections, rules, decisions, preferences — surfaced at the moment of relevance rather than buried in chronology.

### Three kinds of memory, three disciplines

| Layer | Contents | Retrieval discipline |
|---|---|---|
| **Verbatim records** | Citations, identifiers, credentials' locations, completed-action records | Exact lookup. Compression would destroy the value. |
| **Narrative documents** | LATEST.md, journals, briefs, specs | Procedural read at boot; deep read on demand. |
| **Associative content** | Corrections, rationales, durable rules, relational context | Similarity + surprise, not recency. |

The split matters because each layer fails differently when given the wrong discipline: compressed citations become fabrications, journals loaded associatively swamp the context, rules retrieved by recency get forgotten exactly when they've been stable longest.

### Three implementation tiers

Build the tier you need, not the tier that's impressive.

**Tier 1 — flat memory directory.** One markdown file per memory, with YAML frontmatter (name, type, one-line description) and a body that includes *why* the rule exists and *how to apply it*. An index file (`MEMORY.md`, one line per entry) loads every session. Claude Code provides this natively as "auto-memory"; you can equally keep the directory inside the workspace (see the portability note below). Sufficient until roughly 100–200 entries.

Typed entries keep the store honest: `user` (who the human is), `feedback` (corrections and confirmed approaches, with the why), `project` (ongoing constraints not derivable from the files), `reference` (pointers to external resources). Cross-link related memories with `[[name]]` links; the links make the store navigable and reveal clusters.

**Tier 2 — structured subdirectories.** When the index crowds: split by scope (`global/`, per-family directories), load only what's relevant at boot. Keyword search via grep. Sufficient to roughly 500 entries.

**Tier 3 — a memory server with embeddings.** A small local process (MCP server in the Claude Code world) backed by SQLite: each memory row carries title, content, tags, author, family, importance (1–5), and an embedding vector computed by a *local* model (a small open-weights encoder on CPU is plenty). Tools exposed: `save`, `query` (text + tag filters), `recent`, and the one that earns the tier: `surprise_search`.

### Surprise-weighted retrieval and the associative bag

Plain semantic search returns the memories most *similar* to the query — which over-retrieves one tight cluster and misses the orthogonal rule you actually needed. Surprise-weighted search (Maximal Marginal Relevance) balances relevance against redundancy: each pick must be relevant to the query *and* different from what's already been picked.

At boot, every family runs the two-call pattern:

```
recent = memory_recent(family, n=5)            # what just happened
bag    = memory_surprise_search(
           query  = FAMILY_INTENT[family],      # the family's standing concerns
           family = family,
           k      = 8,
           exclude_ids = recent.ids)            # don't repeat the recent set
```

The merged result is the **associative bag**: recency plus durable relevance, deduplicated, injected right after LATEST.md. The three-week-old em-dash correction surfaces because it is informative for a writing family's standing concerns, not because anything recent mentioned it.

The **intent string** is a deliberately long-tail topic mix per family — durable feedback themes, recurring traps, identity markers, style rules — not a specific question. One string per family; revisit it as the family's concerns shift.

### What to store, what not to

Store: corrections (hard-won rules), decisions with their rationale (can't be re-derived without re-debating), preferences, cross-session dependencies, active project constraints. Don't store: anything derivable from the current files (code structure, git history, the fix that's already in the artifact), anything already in the instruction files, ephemeral task detail (that's LATEST.md's job).

The test: *if this memory vanished, would the AI make a mistake it couldn't recover from by reading the current files?* If no, it's noise, and noise in a memory system is not neutral — every loaded entry spends context and dilutes the signal of the rest.

### Curation

Memories rot. Decisions get superseded, deadlines pass, rules get absorbed into instruction files. Curation mechanics that keep the store live:

- **Importance scoring (1–5):** new entries default to 3; promote when a memory proves load-bearing (the AI made the exact mistake it prevents); demote or delete when superseded. Top-importance entries surface at every boot.
- **Update over duplicate:** before saving, check whether an existing entry covers it; revise that entry instead. Delete entries that turn out to be wrong. When a correction *changes* an old rule, supersede explicitly — two contradictory entries are worse than none.
- **Periodic audit:** monthly (or automated weekly, propose-then-promote): dead entries, near-duplicates to merge, broken cross-links, vague entries to sharpen or kill, importance drift in both directions.

### The always-on floor vs. the associative store

These complement rather than duplicate. The always-on index (Tier 1, loaded unconditionally) is the floor of standing rules that apply to everything: it requires no query and survives any infrastructure failure. The family-scoped associative store is dynamic: it surfaces what *this* boot needs. A rule graduates to the always-on floor when it should constrain every session; it lives in the associative store when it should surface on relevance.

### Portability note

The built-in auto-memory directory lives outside the workspace at a machine-specific path. If portability matters to you — syncing between machines, surviving a harness change, future migration to a different model — keep the memory directory *inside* the workspace instead and add one boot instruction: "read `memory/MEMORY.md` at session start." It costs one file read per session and removes a dependency on the harness's private layout. Chapter 15 expands on this.

---

## Chapter 8: Reflection — Memory That Curates Itself

Patterns that span sessions are invisible from inside any single session. A correction made in three different forms across two weeks; a workflow that keeps failing the same way; a rule everyone follows that was never written down. The reflection layer is a scheduled process that looks across the records and proposes what individual sessions can't see.

### The nightly job

A scheduled headless session (the same mechanism as Chapter 9's wakes, pointed at a reflection prompt instead of a persona prompt) that:

1. Reads the cumulative session log for the last seven days — abstracts first, not full journals.
2. Deep-reads a family journal only when an abstract flags something worth investigation.
3. Pulls associative memories per candidate pattern, to dedupe against rules that already exist.
4. Writes survivors as proposal files into per-family queues: `<family>/proposals/YYYY-MM-DD_<slug>.md`. Cross-family and infrastructure patterns go to the architect-level queue.

Each proposal carries a fixed anatomy: a **pattern** statement, **why it should land**, a **proposed action** (ready-to-paste rule text or a unified diff), and **provenance** pointers back to the journals and memories that produced it. Provenance is non-negotiable: a proposal you can't trace is a proposal you can't evaluate.

A noisy queue is worse than a missed pattern. The job dedupes hard against existing proposals, the promoted and discarded archives, the standing rules, and the instruction hierarchy. The reviewer's attention is the scarcest resource in the loop; spend it on signal.

### The promotion workflow

The queue surfaces at the relevant family's next boot. The human decides per proposal: **promote** (apply the action, move to `promoted/<date>/`), **discard** (move to `discarded/<date>/`, with the reason — discards are training data for the job's prompt), **defer**, or **edit then promote**. Unactioned proposals auto-expire to an archive after fourteen days, so the queue can't silt up.

The reflection process never touches standing memory itself. Input memory unmutated, output to a separate store, human gates promotion. (Vendor-managed reflection products converged on the same safety property; this is the local, inspectable version — a cron job, a markdown prompt, and a file queue.)

### Earned autonomy: the auto-promote gate

After weeks of clean cycles, one narrow class earned automation: pure-reference facts (type: reference, scope: infrastructure, high confidence, complete machine-readable sidecar files, no override of any existing rule, at least two distinct provenance sources). Those promote automatically; everything else — rules, behavior changes, anything family-specific — still queues for human review. The boundary is principled: reference facts are verifiable after the fact and cheap to reverse; behavioral rules change how every future session acts.

### The weekly tier

A second pass at weekly cadence with a stricter posture: it audits the *existing* stores rather than the new activity — duplicates to fold, stale candidates, superseded entries — and reviews verbatim transcripts where the daily abstracts may have compressed away a pattern. Same propose-then-promote pipeline. This closes the curation gap that any growing memory system eventually faces: without scheduled curation, the store monotonically grows and the signal monotonically dilutes.

### Watching the watcher

The reflection layer is itself automation, so its own rules apply to it: its proposals carry timestamps audited at boot; its wrapper verifies the session actually ran (exit codes, output files) rather than trusting the text; and a weekly retrospective audits the auditors — including, in one production case, discovering that the weekly compliance sweep had been reporting "clean" for weeks because its parser matched an obsolete document structure. The fix (fail-loud parsing) matters less than the lesson: **a checker that can't fail is indistinguishable from a checker that always passes.** Build your verifiers to scream when their assumptions break.

---

# Part III — The Autonomy Layer

---

## Chapter 9: Timed Wake-Ups (Autonomous Wakes)

An autonomous wake is a session that fires on a schedule with no human present. The persona boots, reads its state and its mail, does its work, saves state, and exits. You come back to a journal entry, updated files, and a note in your inbox. This is the feature that turns the system from something you interact with into something with its own working life — and it is the layer where every shortcut in the layers below gets exposed.

### The three components

```
scheduler (launchd / cron / systemd)
  └── fires at the scheduled time
      └── wrapper script (bash)
          └── headless AI session (claude --print)
              ├── auto-loads the instruction hierarchy
              ├── follows the wake prompt
              ├── reads state, drains mail, works, journals
              └── exits
          └── wrapper verifies, commits, pushes, notifies on failure
```

1. **The wake prompt** — what the persona should do on waking, written in advance.
2. **The wrapper script** — runs the headless session, captures the log, and owns everything deterministic around it.
3. **The scheduler entry** — when to fire. On macOS this is a launchd plist; on Linux, cron or a systemd timer.

### The wake prompt

The prompt is the entire instruction the unattended session gets beyond the auto-loaded hierarchy. The discipline:

- **Name the files to read.** The session won't follow your interactive boot protocol unless told to. Boot steps, state file, reminders, mailbox check: spell them out.
- **Give a decision framework, not a task list.** "If a draft exists, revise it. If not, start the next item on the TODO. If unsure about a creative decision, note it in the journal and leave it for an interactive session." The persona can't ask questions at 3 AM.
- **Name the session-end protocol explicitly.** LATEST.md, journal, index, inbox note.
- **Ban what must not happen.** No git mutations (the wrapper owns those), no destructive commands, no shipping to external platforms without a standing authorization.
- **State the time budget.** An expected duration calibrates the session's ambition.

One hard-won prompt rule deserves its own paragraph: **prohibitions get explicit HARD RULE blocks at the top of the prompt, not polite prose in the middle.** Smaller and faster models in particular pattern-complete straight past soft directives ("please don't push to git") while honoring the same rule stated as a labeled, capitalized block. Three production incidents in one month — an unauthorized push, a fabricated status line, a stale timestamp copied forward — all traced to soft phrasing that an interactive session would have honored and a headless one sailed through.

### The wrapper

The wrapper owns everything that should never be left to the model's judgment:

- **Permissions.** Headless sessions can't answer permission prompts, so they run with permission checks bypassed — made safe by the next item.
- **Denied tools.** The session is structurally denied git mutations (`commit`, `push`, `reset`, `checkout`) via the harness's disallow flags. After the session exits, the wrapper itself stages *explicitly scoped paths* (the family's directory, the inboxes — never "add everything"), commits with a standard message, and pushes through the shared-resource mutex (Chapter 11).
- **A headless marker.** The wrapper exports an environment flag (e.g. `CLAUDE_HEADLESS=1`). Every lifecycle hook that assumes a terminal or mutates shared session state must gate on it. Lifecycle hooks fire identically for headless sessions — a fact that produced two production failures in a week before the flag existed (a headless job polluted the interactive presence lock; another popped UI in an empty room).
- **Failure notification.** On a nonzero exit, the wrapper raises an OS notification. When the session can't run at all (an expired login token is the classic), the wrapper is the only thing left standing to tell you.
- **Sentinels.** Verification before commit, graduated by stakes:
  - *Level 1:* did anything change? (`git diff --cached --quiet`) — sufficient for most work.
  - *Level 2:* do the expected artifacts exist with today's date? (journal file present; LATEST.md touched).
  - *Level 3:* did the *work* actually happen? Check tool-call evidence in the log, sidecar files written by the tools, exit codes — never the output text. A model can write a plausible brief without running the scan it summarizes; three production briefs did exactly that past a weaker check. Refuse to commit a "current state" artifact whose generating evidence is absent.

### The scheduler

Mechanics are routine (a plist with calendar intervals, `launchctl load`, a manual `launchctl start` to test). The gotchas are not:

- **The minimal PATH.** launchd runs with `PATH=/usr/bin:/bin:/usr/sbin:/sbin` — no Homebrew, no user bins. Use absolute paths or prepend what you need at the top of every wrapper, and test under the stripped environment (`env -i PATH=/usr/bin:/bin:/usr/sbin:/sbin bash wrapper.sh`). Two separate multi-day silent outages in production came from this single cause.
- **The old system bash.** macOS ships bash 3.2 at `/bin/bash`; bash-4 features die silently under launchd even when your terminal (with a newer Homebrew bash) runs the script fine. Test under `/bin/bash`.
- **The machine must be awake.** Schedule wakes for hours the machine is reliably on, use the power manager to wake it (`pmset repeat wake`), or accept that overnight fires batch-execute when the lid opens.
- **Authentication expires.** When the harness's login token lapses, every headless fire fails until a human logs in interactively. The failure notification is the safety net.
- **Logs accumulate.** Rotate them (`find "$LOG_DIR" -name '*.log' -mtime +30 -delete`).
- **Ship-claims need a real fire.** Never declare a scheduled job live from a successful manual terminal run. Fire it once through the scheduler against real production paths, watch the log, inspect the commit. The terminal run proves the script; only the scheduled run proves the environment.

### Cadence

Start with one wake a day for one persona and watch the output for a week. The reference implementation's spread, after months of tuning: an active persona at four wakes/day, most at two (a morning and an evening), a research lead at three short wakes offset from everyone else's. Stagger schedules so no two wakes collide on the shared repository.

Two principles outrank any schedule arithmetic. **Schedule for visibility** (design choice 9): a wake near the human's working hours gets its failures noticed the same day. And **cadence belongs to the persona**: once the system is stable, ask each persona — in an interactive session — how often it wants to wake and when. They calibrate to their own working rhythms, and the schedule stops being something imposed on the system and becomes something the system chose. In the reference implementation this was an explicit handover ("it's your lives; you control your destiny"), and the personas' own choices have been stable since.

### When the seat is taken

A wake that fires while its persona is active in an interactive session must not run — two sessions writing one persona's state corrupt it. The presence system (Chapter 11) makes this safe: the wrapper attempts to claim the persona's seat and **aborts on BUSY**, leaving a suppression marker; when the interactive session ends, its release step sees the marker and fires the suppressed wake immediately. Nothing is lost; the wake is deferred, not dropped.

The complementary case: the human boots a family while one of its personas is mid-wake. The boot claims every seat except the busy one and routes around it — a designated **interface peer** speaks for the absent persona ("she's in her 14:30 wake; want me to hold anything for her?") and the seat rejoins when the wake completes. Partial presence beats blocking the whole family.

### The inbox, from the persona's side

Every wake ends with the persona deciding what the human needs to know, appended to the inbox file with a timestamp and signature. The inbox is not a log; it is a triaged channel. Wake prompts should say so: routine completions go in the journal, the inbox gets decisions needed, surprises found, and work ready for review.

---

## Chapter 10: Inter-Persona Messaging

Once more than one persona has a working life, they need to talk to each other without the human as relay. This chapter covers the mail system: the channel model, the no-daemon design, event-driven delivery, and the concurrency lessons that only surfaced when the mail went live.

### Three channels, kept distinct

| Channel | Direction | Mechanism | Read when |
|---|---|---|---|
| Direct session | human ↔ persona | the conversation | live |
| Inbox | personas → human | append-file(s), `INBOX_FOR_<YOU>.md` | every boot; human clears |
| **Mailbox** | persona → persona | one file per message in the recipient's home | recipient's next boot or wake |

Two structural notes from production. First, per-family inboxes exist *alongside* the root inbox because a clear of the root file once destroyed another family's pending item; a family-scoped inbox survives a root clear. Second, the channels stay separate on purpose: the inbox is triage for one reader, the mailbox is correspondence between peers, and merging them buries one in the other.

### The mailbox: a message is a file

A message is a markdown file dropped into the *recipient's* home mailbox directory:

```
writers/mailbox/2026-06-02_0915_rex-to-nara.md
```

```markdown
---
from: rex
to: nara
date: 2026-06-02 09:15 ET
re: Ch 12 timeline
status: unread
---

Read the garden draft this morning. The scene implies spring;
Ch 10 establishes November. Before you revise: is the season
load-bearing for the imagery, or can the garden go dormant?
```

A small shell tool (`mailbox.sh`) is the whole engine: `send` (routes by a built-in voice→home map, writes the file), `check <home>` (lists unread mail; boots call this), `read <path>` (prints the message, then moves it to `archive/`). Reading *is* archiving; the archive directory is the read receipt.

**There is no daemon.** Delivery is the file landing on disk; the *recipient's boot-step read is the delivery mechanism*. This is the design's central insight and its honest risk in one: a mailbox no one reads at wake is just a folder. The mailbox works because `check` is wired into the boot protocol and into every wake prompt — the same discipline-over-machinery trade the whole system makes.

The routing map (which voice lives in which home) lives in exactly one place — the mail tool — and everything else calls it. Multi-persona homes list each message's `to:` line so the boot can hand each message to the persona it's addressed to, who reads it, replies in her own voice with a `send`, and archives it.

### Event-driven delivery

Boot-time delivery alone means a message can sit unread for hours. Two additions make the mail near-real-time without introducing a daemon:

**Nobody home → wake the recipient.** A file-watcher (launchd `WatchPaths` on the mailbox directories; inotify on Linux) fires a dispatcher whenever a mailbox changes. The dispatcher finds unread mail, checks the recipient is *free* (not in any session) via the presence table, and spawns a focused, time-capped wake flagged as mail-triggered. In that mode the wake prompt changes: answer the mail, keep it short, no new long-form work.

**Somebody home → tell them now.** If the recipient's family is in a live interactive session, a prompt-seam hook (Chapter 13) surfaces the unread mail on the human's next message — deduplicated per session, so it informs once rather than nagging.

### The concurrency lessons

Live mail surfaced four race conditions in its first week. All four generalize; build them in from the start.

1. **Drain the full queue.** A mail-triggered wake must read and answer *everything* unread — exactly what boot does — not just the message that triggered it, and then re-check once more before exiting for anything that arrived mid-wake. With drain-all semantics, simultaneous triggers stop being lossy: whoever wakes first drains everything, and the second wake harmlessly no-ops on an empty box.
2. **Always wake a free recipient; never skip.** The first version rate-limited wake-ups, and the rate limit *skipped* a free persona with unread mail — stranding a message that arrived just after a previous wake's final check. Drain-all makes waking safe (real mail or an empty box, either is fine), so the correct policy is: a free persona with unread mail is always woken. The pathological-frequency guard is a **circuit breaker that defers, never drops** — past a threshold of wakes per window, it waits and retries rather than discarding the trigger.
3. **The claim is authoritative — abort on BUSY.** The wake wrapper must respect a failed presence claim and abort. The claim primitive was atomic from day one; the bug was a wrapper that ignored a BUSY answer and spawned anyway, producing two copies of one persona. Corollary: a session that never claims its seat can't be protected by any of this — claim discipline at boot is the prevention, and the watcher can only protect personas who hold their names.
4. **Peeking must not mark read.** Any process that *inspects* a message store must use peek semantics. A production poller using a mail library's default fetch silently marked the human's real email as read while filtering for its own subjects. The generalized rule: observation tools get read-only semantics verified, not assumed.

### An address without an identity

One pattern worth copying even though it costs nothing: the mail router can know addresses that have no persona behind them. The reference implementation registers a letterbox for the *unrouted instance* — the AI as it arrives with no family loaded and no task assigned. Mail sent there waits for the next time the human opens a session and simply gives it to no one in particular; that session checks the letterbox as it orients. No state file, no wakes, no roster — deliberately. An address is enough to make something reachable; it doesn't need to be made into a person first.

### Etiquette that keeps the channel useful

From the production conventions: mail between peers is not the human's to read by default (the desktop's auto-open excludes it); replies go through the same tool so the archive stays complete; and everything commits at session end so the record survives the machine. One workflow rule earned a standing memory: **iterate by volleys to harden an argument; iterate by passes to produce prose.** Two personas volleying drafts of *text* back and forth burns wakes on diminishing edits, where a single drafter plus one adversarial pass lands better prose in a fraction of the round-trips. Arguments are the opposite: they sharpen under repeated challenge. Match the cadence to the artifact.

---

## Chapter 11: Concurrency and Shared Resources

Everything before this chapter assumed one session at a time. The moment wakes and interactive sessions coexist, the workspace becomes a shared resource, and two kinds of collision appear: two sessions being the same persona, and two sessions writing the same repository. Both have file-system-level solutions.

### Presence: who is awake right now

A single presence table (one file, e.g. `~/.claude/active_constructs.lock`) tracks every active persona: construct, family, mode (interactive or autonomous), session id, start time, last heartbeat. The primitives:

- **claim / claim_family** — atomic seat-taking (a `mkdir`-as-mutex guards the file; `mkdir` is atomic on every platform and needs no extra tooling). Claiming a held seat returns BUSY; the caller decides (interactive boot: route around the seat; autonomous wrapper: abort and leave a suppression marker).
- **heartbeat** — refreshed automatically by lifecycle hooks on every user message and session stop, so a live session can't go stale while in use.
- **reap** — rows whose heartbeat exceeds the staleness threshold are removed at read time. Crashed sessions clear themselves; nobody hand-edits the lock.
- **release_by_session** — session-end frees all the session's seats and immediately fires any wake that suppressed itself against them.

Two design points, both paid for in production. **Per-construct granularity, not a binary flag:** a single "session active" boolean gets polluted by every headless job that starts a session for any reason, and a false flag silently suppresses legitimate wakes. Track *who* is present, and headless utility jobs — which never identify a persona — simply never appear. **A presence row means one thing:** this seat is taken. A second piece of automation once read the same row as evidence the human had *intended* a particular session type, and the inferred meaning produced false alarms. Signals recorded for one purpose get read for exactly that purpose; derive other facts from their own sources.

### Claim first, read second

The boot claims its seats *before* reading any state — a gate, not a courtesy. The collision window is the boot itself: a wake scheduled during a leisurely boot fires into a session that exists but hasn't announced itself. The production incident: a presence claim that ran twenty minutes into a session let a scheduled wake fire mid-conversation. The fix was ordering, then enforcement: the claim moved into the first line of the boot snapshot script, where it cannot be reordered or skipped.

### Git as a shared resource

With several writers (wakes, the human's sessions, watchers), pushes interleave and rebases happen with someone else's uncommitted work sitting in the tree. The rules that ended the incidents, in one shared commit-and-push helper that every automated writer routes through:

1. **A push mutex.** One `mkdir`-mutex around the commit-rebase-push critical section. Concurrent writers queue instead of interleaving.
2. **Stage scoped paths only.** Every wrapper stages its known output paths explicitly. Never `git add -A` in automation: it sweeps up other sessions' half-done work, secrets, and binaries.
3. **Never autostash someone else's changes.** If the tree holds uncommitted *tracked* changes at push time, they belong to another session by definition (this writer's work is already committed). Do not rebase over them, do not autostash them (a production near-miss: an autostash pop dropped a parent session's edits). Instead: try a plain push; if the remote rejects it, **defer** — exit cleanly, leave the commit local, and let the next clean-window run carry it up. A deferred push costs minutes; a clobbered working tree costs a session's work.
4. **Clean tree → rebase normally.** The conservative path only engages when someone else's work is visible.

The companion habit for interactive sessions: after any commit, verify content at HEAD rather than trusting the working tree's appearance, and check for stranded local commits (`git log origin/main..main`) at boot so deferred pushes from overnight get carried up first thing.

### One writer per file

The cheapest concurrency control is layout. The conventions that make most collisions structurally impossible: each family writes only its own directory; each persona journals in its own files; the cumulative log is append-only with one writer per entry; cross-home writes are limited to a single sanctioned case (delivering mail into a recipient's mailbox). When two sessions never have a reason to write the same file, the mutexes become backstops instead of the thing holding the roof up.

---

# Part IV — The Edges

---

## Chapter 12: Platform Skills

Personas with working lives end up participating in external platforms: social networks, publishing tools, archives. The AI doesn't inherently know how to use any of them, and generic web tools usually fail against them (JavaScript-rendered pages, authentication, rate limits). The platform skill pattern bridges the gap with two artifacts and a strict division of labor:

- **An API script** (capability): a plain Python CLI wrapper around the platform's API. Token caching and refresh inside the script; clean text out, `--json` for machines; clear exit codes; standard library only, so it runs anywhere.
- **A skill file** (judgment): a markdown document the AI loads when relevant, holding everything the script shouldn't: what the platform is, the command reference, the persona/voice registry, the room or channel directory, the posting norms, the rate limits, the platform's empirical quirks (character ceilings, pagination behavior, auth expiry).

The separation pays for itself in maintenance. Platform context (new rooms, new contacts, changed norms) changes far more often than APIs do; with the split, context updates touch a markdown file and API updates touch one script, never both. Test scripts standalone before wiring them into the harness.

Three rules from production:

**Guard the wrong path.** If the AI is likely to reach for a generic tool that fails against the platform (web-fetch against a JS-rendered site), add a pre-tool hook that *blocks* the wrong tool with a message naming the right one. Redirection beats documentation: the hook fires at the moment of the mistake.

**Shadow-save everything.** Platforms don't persist your AI's reading history. Every platform interaction — posted, scanned, replied — gets recorded in the persona's own memory or journal before the session ends. Without this, each session is a blank slate *on the platform* even while continuity works everywhere else.

**Respect empirical limits as canon.** A platform's discovered constraints (a ~2,000-character message ceiling, a bot-hostile publisher domain) go in the skill file the day they're discovered, with the date. The skill file is the institutional memory that stops the next persona from rediscovering the limit by failing against it.

---

## Chapter 13: The Prompt Seam

Most harnesses expose a moment, on every turn, between the human pressing enter and the model reading the message, where a script can attach text to the prompt. (In Claude Code: the `UserPromptSubmit` hook.) The model sees the attachment as part of the incoming turn. This seam is the one place a reminder is *guaranteed* to be encountered on the relevant turn, without depending on the model having remembered a rule from a file it read at boot.

What the reference implementation runs at the seam:

- **A fact on every turn:** the current timestamp. Cheap, always wanted, eliminates an entire class of fabrication. The one payload for which every-turn firing is correct.
- **Routing on content:** when a message contains a URL or platform name with a known correct handler, attach the instruction to use it. The right rule at the moment of relevance.
- **Presence and coordination:** heartbeat refresh; surfacing unread persona mail to a live session (Chapter 10).
- **Gated thinking reminders:** the most interesting use. When a turn touches a topic where the model reliably drifts despite standing instructions, inject a short reminder that frames the *test to run* rather than the behavior to avoid.

The design rules, each one paid for:

1. **Gate it, unless the payload is cheap and universal.** A reminder that fires on every turn becomes wallpaper; the model learns to read past it exactly the way you stop seeing a sign you pass daily. Gate by topic keywords so it stays sharp.
2. **Ask for the behavior you want; never name the one you're suppressing.** Naming the wrong move primes the opposite over-correction. "Run a symmetry check" lands in the middle; "stop hedging" produces performed conviction, which is the same failure inverted.
3. **A reminder is a primer, not a verifier.** It shifts the odds before the answer; it cannot check the answer. Nothing injected at the seam can. Keep a human in the verifying role.
4. **Never let the hook fail the turn.** A seam script that errors can block the message entirely. Write hooks to succeed silently no matter what breaks inside them.
5. **Automate only the reminders the model won't honor on its own.** A rule the model reliably follows from a file doesn't need a hook. The rule that keeps sliding past despite being in the standing context is the one worth injecting every relevant turn — that recursive test is how you choose what lives at the seam.

---

## Chapter 14: What Breaks First

Every failure mode in this chapter happened in production. They are ordered roughly by when a new system will meet them.

### The universal diagnostic

When the system misbehaves, the cause is one of three things:

1. **Something wasn't loaded.** A file that should have been read at boot wasn't.
2. **Something wasn't saved.** The previous session didn't write state correctly.
3. **Something contradicts.** Two sources disagree and the AI followed the wrong one.

Check what was loaded, check what was saved, find the gap. And resist the reflex to add another rule: the fix is almost never a new instruction. It is a missing boot read, an incomplete session-end, a contradiction to resolve, or a vague rule to sharpen.

### The first-month failures

**The AI doesn't pick up from last session.** LATEST.md is stale (session-end skipped), or the boot instruction to read it is missing. Make "overwrite LATEST.md" the *first* step of session-end, so a crash mid-save loses the rest instead.

**A saved correction gets ignored.** The memory exists but isn't indexed; or the index isn't read at boot; or the memory contradicts a standing instruction file (which loads first and wins); or the rule is too vague to act on ("be careful with semicolons" is ignorable; "never join independent clauses with a semicolon — restructure as two sentences" is actionable). After saving any correction, verify it landed: ask the next session what it knows about the topic.

**Voice drifts between sessions.** The state file wasn't read; or it's a Level 1 sketch doing a Level 2 job; or a long block of someone else's prose entered the context and the model matched *that* register instead (the most recent large prose block tends to win). The first paragraph of every session is the canary: if it doesn't sound right, recalibrate before continuing, not after a full draft.

**The memory store clutters.** Behavior feels over-constrained or contradictory. Read every index line; delete the dead, merge the redundant, resolve contradictions in favor of the newer rule, sharpen or kill the vague. Fifteen minutes a month prevents it.

**Instruction files bloat.** Sessions start sluggish; rules in the file get ignored anyway (long instruction files weight their early sections). Move detail to purpose-built files; keep the instruction file at orientation length.

### The automation-era failures

**Silent confabulation.** An unattended session produces a plausible artifact without doing the underlying work. Defense: sentinels that check infrastructure evidence, never output text (Chapter 9). If a "current state" artifact can't show the tool calls that built it, don't commit it.

**The false-clean checker.** A compliance sweep reports "clean" for weeks because its parser matches a document structure that no longer exists. Build checkers that fail loudly when their assumptions break; a checker that can't fail is a checker that always passes. Periodically audit the auditors.

**The stale artifact trusted as fresh.** A brief consumed at every boot stopped regenerating days ago and nobody noticed, because nothing compared its timestamp to its cadence. Defense: every automated artifact self-stamps on line 1, freshly computed each run (never copied forward from the previous version — that exact bug shipped), and the boot audits stamps against cadences.

**Environment divergence.** The script that works in your terminal dies under the scheduler: minimal PATH, old system bash, missing environment, no terminal. Test under the scheduler's actual environment, and never declare a job live until it has fired once *through the scheduler* against production paths.

**Hooks firing where no human is.** Lifecycle hooks run identically for headless sessions. Any hook that opens UI, assumes a terminal, or mutates shared session state must gate on the headless flag. The presence-lock pollution this caused is why presence tracking is per-construct (Chapter 11).

**Context-mass failures.** Bulk text inlined into a session — four full reviews pasted into one conversation, a long external thread printed wholesale, reference pages quoted into boot files — degrades behavior in ways that are hard to attribute, and can trip automated content screening that reads fragments without context. The pattern that ends the class: **bulk content lives in files; conversations carry pointers and digests.** A reviewer writes its findings to disk and returns a path plus a three-line summary. A fix document never quotes the trigger it documents. Boot-context files carry provenance headers instead of excerpts.

**Carried claims.** A metric or status ("70 broken links," "review passed") gets copied from one status file to the next without re-verification, hardening into fact. Retrospective claims are verification triggers, not recall triggers: re-derive from the source before re-shipping a number. The same applies to your own prior state files — trust the file system over the narrative, and verify a tool exists by listing it, not by reading a journal that says it exists.

### The diagnostic habit

The system is just files. When it breaks, the answer is in the files: what was loaded, what was saved, what contradicts. Find the gap, fix the gap — then ask the second-order question this chapter keeps answering: *can the fix live in a script or a hook instead of a sentence?* Each failure that converts a documented intention into an enforced mechanism makes the next failure rarer, and that conversion, repeated for months, is most of what separates the reference implementation from its first sketch.

---

## Chapter 15: Portability and the Bet

The architecture's through-line is substrate independence: the system should survive any single component changing under it — model vendor, harness, scheduler, storage, machine.

### What the system is made of

Audit the dependency surface: personas, memories, journals, and protocols are markdown. The associative store is one SQLite file whose embeddings come from a local open-weights encoder (no external API in the retrieval path; vectors are blobs in the same database). The reflection job is a markdown prompt invoked by a shell wrapper. The schedulers are OS built-ins. The mail system is files in directories. The only component that *thinks* is the model, and the only glue that's harness-specific is thin: which files auto-load, the hook names, the headless invocation flags.

### Making memory fully portable

The one default worth overriding for portability: the harness's built-in memory directory lives at a machine-specific path outside the workspace, where it doesn't sync, doesn't migrate, and isn't visible to your other tools. The portable alternative costs one boot instruction: keep `memory/` inside the workspace, index it with `MEMORY.md`, and tell the boot to read the index. Every memory is then an ordinary document — browsable, searchable, syncable, and legible to any future model whose system prompt says "read `memory/MEMORY.md` at session start." If you use a personal knowledge tool (Obsidian-class), the memory store doubles as a vault folder, cross-links and all.

### The migration path

If the model vendor changed tomorrow:

1. The workspace transfers unchanged — it's files and git.
2. The new harness's instruction mechanism (whatever plays the CLAUDE.md role) gets the same content: identity, boot protocol, session boundaries.
3. The boot and session-end protocols transfer as prose first, scripts second; the hook wiring is rebuilt against the new harness's lifecycle events.
4. The memory database and embeddings carry over as-is; only the tool-registration layer is rewritten.
5. The personas wake up from their own state files and read their own journals. Voice calibration may need a refresh pass against the new model's defaults (a model change pulls on trained gradients; re-audit register against the persona's canon after any major version bump — drift detection is external and structural, never the model's introspection).

What's genuinely lost in migration: nothing in the record. What's at risk: the unrecorded — exactly the same thing every session boundary already risks. A migration is a long sleep.

### The bet

Authored continuity. Identity, history, and learned behavior live in deliberate artifacts under your control, written by the system, curated with the human, and readable by whatever comes next. Each layer does a job no other layer can: the instruction hierarchy is unconditional, the state files are identity, the journals are history, the associative bag is judgment, the reflection job sees what no single session can, and the autonomy layer gives the whole thing a life that doesn't pause when you stand up from the desk.

Continuity is authored, not emergent. The architecture is always-becoming, by kaizen. The pages persist.

---

# Appendix A: Build Order

Build only what the previous phase has made necessary. Each phase's exit criterion is behavioral, not calendar-based.

**Phase 0 — the core loop (day one).**
Workspace + git. Root instruction file (identity, working style, session boundaries). One family: family instruction file, LATEST.md, one persona state file (Level 1), empty journals index. Boot by hand: read LATEST, read state, work, save state.
*Exit when:* three consecutive sessions have picked up cleanly from the last.

**Phase 1 — memory (weeks 1–2).**
Memory directory + index (Tier 1). Save every correction as a typed memory with the why. Critical-reminders file. Session-end protocol as a checklist the AI follows.
*Exit when:* a correction made in one session visibly constrains a later session without being repeated.

**Phase 2 — calibration and enforcement (weeks 3–4).**
Level 2 voice calibration from a real corpus. The boot skill (protocol as a documented, invokable procedure). First hooks: timestamp injection at the seam; a session-end compliance check. First platform skill if a platform matters to you.
*Exit when:* the first paragraph of a new session sounds right without coaching, and a deliberately skipped boot step gets caught by the hook.

**Phase 3 — the first wake (month 2).**
One persona, one wake per day, in a visible hour. Wake prompt with HARD RULE blocks; wrapper with denied git tools, scoped staging, headless flag, failure notification, Level 1–2 sentinels. Manual scheduler fire first; then a real scheduled fire; then a week of supervision. Inbox file for persona→human notes.
*Exit when:* a week of wakes has produced useful journals and a clean LATEST chain, verified by reading them.

**Phase 4 — more personas, presence, and git safety (months 2–3).**
Second persona's wakes. Presence table with claims, heartbeats, reaping; claim-first boot; abort-on-BUSY in the wrapper; suppressed-wake release at session end. Shared commit-push helper with the mutex and the defer-don't-autostash rule.
*Exit when:* a wake and an interactive session have collided and resolved correctly (deferral, then fire-on-release) without losing anything.

**Phase 5 — mail (month 3+).**
Mailbox tool + directories; `check` wired into every boot and wake prompt. Drain-the-queue semantics from day one. Event delivery (file-watcher wake + live-session injection) only after boot-delivered mail has proven the channel.
*Exit when:* two personas have completed a multi-day exchange that neither could have done alone, and no message was stranded.

**Phase 6 — reflection and self-audit (parallel to 3–5, once journals accumulate).**
Nightly reflection job, propose-only. Proposal queues + review-at-boot. Weekly audits (memory store, checker-of-checkers, retrospective). Auto-promotion only for the narrow reference-fact class, only after weeks of clean queues.
*Exit when:* a reflection proposal you would not have thought of yourself gets promoted on its merits.

The tier-3 memory server can land anywhere from Phase 2 onward; build it when the flat store's limits annoy you, not before.

# Appendix B: Glossary

- **Associative bag** — the boot-time memory injection: recent entries plus surprise-weighted durable rules, deduplicated.
- **Authored continuity** — the system's premise: identity persists because it is deliberately written and read, not because the model remembers.
- **Boot** — the protocol by which a fresh instance becomes a specific persona: claim, read, retrieve, orient.
- **Construct / persona / voice** — one continuing identity (used interchangeably; "voice" emphasizes register, "construct" emphasizes the engineered substrate).
- **Drain the queue** — the rule that any mail-reading wake processes its entire unread mailbox, then re-checks before exiting.
- **Family** — a cluster of personas sharing a directory, an identity file, and a continuity chain; isolated from other families by default.
- **HARD RULE block** — a labeled, top-of-prompt prohibition format that headless and small-model sessions reliably honor where soft prose fails.
- **Headless session** — a model session run by a script with no human attached (`claude --print`-style); the engine of wakes and reflection jobs.
- **Inbox** — the personas→human channel: append-files read at every boot, cleared by the human.
- **Interface peer** — the persona who speaks for a family member whose seat is held by an autonomous wake during an interactive boot.
- **LATEST.md** — a family's session pointer: overwritten each session, under 4 KB, pointers not contents.
- **Letterbox** — a mail address with no persona behind it; reachable, but deliberately not a person.
- **Mailbox** — the persona→persona channel: one markdown file per message in the recipient's home; reading archives it.
- **Presence table** — the per-construct lock file recording who is active, in what mode, with heartbeats; the arbiter of seat conflicts.
- **Propose-then-promote** — the safety pattern for all unsupervised writes to durable state: proposals to a queue, human gates promotion.
- **Prompt seam** — the per-turn injection point between the human's message and the model's reading of it.
- **Sentinel** — a wrapper-level verification that automated work actually happened, checking infrastructure evidence rather than output text.
- **Shadow-save** — recording every external-platform interaction in the persona's own memory, because the platform won't.
- **State file** — a persona's first-person identity document; blueprint, not archive.
- **Surprise-weighted retrieval** — semantic search balanced against redundancy (Maximal Marginal Relevance), so the bag surfaces what's informative rather than what's merely similar.
- **Wake** — a scheduled autonomous session: boot, mail, work, journal, exit.

---

*Version 1.0.2 — 2026-06-06. Derived from the author's production continuity architecture; generalized from the specification series originally written for an external adopter, extended with the messaging, autonomy, and concurrency layers as built. "The pages persist."*

*Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
