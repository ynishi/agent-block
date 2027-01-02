# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- **`agent-mesh` moves from 0.3 to 0.5 and `rmcp` from 3.9 to 3.12**, the first
  versions that do without `chrono`. `agent-mesh` 0.5 needs Rust 1.89. Code that
  takes the `agent_mesh_sdk` types out of `agent-block-core` has to use 0.5 as
  well.

### Deprecated

### Removed

### Fixed

### Security

- The lockfile, which the released binaries are built from, moves past
  RUSTSEC-2026-0620 in `curve25519-dalek` (4.1.4). `openssl` (0.10.83), `h2`
  (0.4.21) and `tokio` (1.51.8) move to patch releases that fix faults.
- `chrono` (RUSTSEC-2026-0543, unmaintained, no fixed version) is no longer a
  dependency.

## [0.44.2] - 2026-12-30

### Fixed

- **Each published crate now carries the README**, so crates.io shows one.
- **The crates that had no keywords have them**, for search on crates.io.

## [0.44.1] - 2026-12-19

### Added

### Changed

- `rmcp` is 3.9 or later, up from 3.0.1.

### Deprecated

### Removed

### Fixed

- The release workflow builds the Apple Silicon binary on `macos-15`. GitHub
  retired `macos-14`, so 0.44.0 is on crates.io but has no GitHub Release.

### Security

- The lockfile, which the released binaries are built from, moves past 27
  advisories in `rmcp`, `rustls`, `rustls-webpki`, `openssl`, `libz-sys`, `h2`,
  `serde_json`, `tokio`, `url`, `snow`, `webpki-roots` and `webpki-root-certs`.
  Two remain: `chrono` (RUSTSEC-2026-0543, unmaintained, no fixed version) and
  `curve25519-dalek` (RUSTSEC-2026-0620), which `agent-mesh-core` holds at 4.x.

## [0.44.0] - 2026-12-19

### Added

### Changed

- The SQLite stack moves together: `rusqlite` 0.43, `rusqlite-isle` 0.7,
  `mlua-batteries-sqlite` 0.9 and `eventsdb-core` / `eventsdb-sqlite` 0.7.
- The MSRV is 1.89, up from 1.88. `rusqlite` 0.43 declares it.

### Deprecated

### Removed

### Fixed

### Security

- The bundled SQLite goes from 3.53.2 to 3.54.1, past RUSTSEC-2026-0459
  (CVE-2026-119375): opening a database together with a `-wal` file of a
  different page size could return uninitialized page-cache memory.

## [0.43.0] - 2026-10-22

### Added

### Changed

- Teal toolchain: `htl` is 0.18 (and `htl-cli` in `mise.toml`) and `mlua-isle` is 0.10. The Teal modules narrow with `is` instead of comparing `type(..)`, which is what htl's `type-guard` lint asks for; the compiled Lua behaves the same. They type lshape with htl's own declaration of its surface — a shape is held as `lshape.AnySchema`, and `lshape.t.fn` is the function shape instead of one built from lshape's private metatable — and the host now takes `lshape.d.tl` from htl rather than from the tree, which keeps a copy for the checker that a test pins to htl's. That declaration names the lshape it is written for (`-- lshape: 0.3`), and `htl check` reports `lshape-version` when the vendored lshape's `_VERSION` is outside it, so a later `htl` that declares another lshape fails the Teal gate instead of the run.
- **Breaking (Teal):** the `lshape.d.tl` the host hands a project's `.tl` checker is now htl's. A project `.tl` written against the old one moves with it: `lshape.Schema` is `lshape.AnySchema` (or `lshape.Schema<T>` for a shape of a known type), `lshape.T` / `lshape.Check` are `lshape.Combinators` / `lshape.Checker`, a function shape is `lshape.t.fn` rather than one built on `lshape.t._internal.schema_mt` (no longer declared), and `lshape._VERSION` is no longer declared. The Lua that runs is unchanged.

### Deprecated

### Removed

### Fixed

### Security

## [0.42.0] - 2026-10-03

### Added

- `coding.fork(log, beat, opts)`: a new run that continues an earlier one
  from the end of `beat` under new conditions — another model, another room,
  other knobs — so two of them can be compared from the same middle of a run
  instead of from the start. The child opens its own session, appends a
  `forked_from` event (`policy.shapes.forked_from`: the parent session, the
  `seq` of the last event copied, the beat, the caller's `reason`, and the
  parent's spend up to there as a reference value), copies the parent's
  record up to the beat's last event — every event but the six only the
  kernel writes — puts the files back as the latest state recorded at or
  before the cut under `opts.repo` — a directory apart from the parent's,
  which the caller may fill beforehand with the rest of the tree the verify
  reads, since the record holds the targets only — and runs the loop on
  from there. Copied, not referenced: the record's only links between events
  are `call_id` and `meta.beat`, so nothing needs re-pointing and the child
  reads alone. The budget is the child's own grant. Refused before any
  session opens: a beat the log does not carry, `"baseline"`, a `repo` a run
  in the history recorded, a `spec` (the task is the copied seed), an export
  with no `parent` id, and a parent run with `checkpoint = false`. What a
  shell command did outside the targets is not restored.
  `policy.lineage(log)` reads the `forked_from` back. `coding.run` itself is
  unchanged; the loop gained an internal entry that starts from a history.
- `coding.run` records the state of the files, on by default (`checkpoint =
  true`, an Exec knob `strict` requires and `config` names). The log held
  every tool call and what it answered but not what the files were, so what
  beat N left on disk had no answer once the run moved on. Now the loop
  appends a `checkpoint` event before the first beat and after every beat
  that landed an edit — every target's version (the fingerprint
  `std.fs.read_versioned` answers), the beat in `meta.beat`, the targets it
  could not read under `missing` — and a `checkpoint_blob` for each content
  the session has not recorded yet (`policy.shapes.checkpoint` /
  `checkpoint_blob`). The loop appends and the policy reads:
  `policy.checkpoints(log)` lists the states and `policy.checkpoint_at(log,
  beat?)` resolves one to contents, from a session or from a finished run's
  export. `coding.restore(log, beat, repo?)` writes a recorded state back —
  under another directory when `repo` is given — and never deletes: a target
  recorded missing is reported and left alone, and what the verify wrote
  outside the targets was never recorded. `result.checkpoints` counts the
  states. The cost is the log's size: each distinct content of every target,
  once. `checkpoint = false` records none.
- `result.config.room` (and the `config` event's `room`): the numbers the
  run's room worked out — `{ window, max_output, limit, held, reserve,
  result_limit, beat_budget, call_reserve? }`, in tokens — beside `values`,
  not inside it. `values` stays the table of knobs a caller can name and
  where each came from; `room` is what was computed from them, so it has no
  `from`, and `call_reserve` is absent when the run gave none. Before this a
  run's log said which shares it ran at but not what one result or one beat
  was allowed, and reading a refusal's `limit` back to its cause meant
  redoing the room's arithmetic from the profile. Nothing that was in
  `config` moved.
- `finish_reason` on an `llm_response` (and on the `llm_result` an
  OpenAI-compatible Port answers): the server's own reason, as it sent it,
  beside the mapped `stop_reason`. The map folds `"stop"` and an absent reason
  onto one `end_turn`, so an empty answer that came back as either left no
  trace of which; now the log says. Absent where the provider sent no string,
  and on the Anthropic side, whose `stop_reason` already is the provider's
  word. `stop_reason` and its vocabulary are unchanged.

### Changed

- `coding.restore(log, beat, repo)` re-roots from the repo the LAST `config`
  event names rather than the first. A run's own log has one, so nothing
  changes for it; a forked run's log holds the parent's, copied, and then
  its own, and the run the log belongs to is the one that wrote the last.

### Deprecated

### Removed

- The window policies no longer take a Port, a conf or a share of their own:
  `policy.window{ fit = { port, conf, reserve } }`, `policy.tokens{ port,
  conf }`, `policy.result_cap{ port, conf, share }`, `policy.thinking_cap{
  port, conf, call_reserve }` and `policy.room_note{ port, conf }` are gone,
  and each of the five takes `room` — a value from `policy.room{ port, conf,
  reserve, result_share, beat_share, call_reserve }` — and nothing else about
  the window (`thinking_cap` keeps `budget`). 0.41.0 took both forms for one
  version and said the older one was on its way out; with it gone the
  division of the window is written in exactly one place per run, which is
  what the room was for. A caller on the older form gets `unknown option
  'port'` (or `'fit'`, `'share'`, `'call_reserve'`) at the line that built
  the policy: build one room and hand it to every seam. `policy.split{ port,
  conf, reserve, used }` is unchanged — it is a reading, and builds the room
  it reads from on the spot. A project whose vendored copy of `coding` still
  wires the older form (the sibling lane's fork does) has to sync that copy
  before moving its binary to this version.

### Fixed

- `coding.fork` no longer restores into the parent's repo under another
  name. It refused `opts.repo` only when the string equalled a repo the
  copied history recorded, so a symlink to it or `a/../a` went through and
  the restore wrote over the parent's files; a directory inside it, and one
  around it (whose tree holds the parent's repo), went through as well. Now
  the directory is made when it is not there, resolved with
  `std.path.absolute` (canonicalize), and compared a whole component at a
  time against each recorded repo, resolved the same way while it still
  exists: the same place, inside, or around it is refused (`/a/repo2` is not
  inside `/a/repo`). The child's repo is the resolved path from then on,
  and its `config` records that. Before any file is written, every file the
  restore will write is checked: its directory is made, resolved, and must
  be the repo or inside it, and a file already at the path must resolve
  inside it, so a symlink planted in the `repo` (to a directory or a file)
  is refused and a refusal leaves no partial restore. A refusal leaves the
  made directories behind, holding no file the fork wrote. `host_types.d.tl`
  declares `std.fs.exists` / `is_dir` / `mkdir` / `walk` and
  `std.path.absolute`.
- `coding.fork` also refuses the aliases a canonical string cannot show.
  A symlink at a target's own path that leads to nothing went through
  (`std.fs.exists` follows it and answers false) and the restore wrote
  through it, creating the file at its far end; now any symlink at a
  target's path is refused, dangling or not — the restore writes regular
  files — and so is a target directory that is a symlink to nothing. A bind
  mount of the parent's repo, or a Linux casefold directory named in
  another case, canonicalizes to another string; now, where the strings say
  neither the same, inside nor around, the child's repo and every directory
  above it that is there are compared with the parent's by device and inode
  in both directions, and the same, inside or around is refused just the
  same. Where the host gives no identity (off Unix) the comparison is the
  strings alone, as before. Still not caught: a mount inside the child's
  repo under a target's directory, and the gap between the check and the
  writes. The identity comes from a new host call, `std.fs.inspect(path)`:
  `{ kind = "file" | "dir" | "symlink" | "other" | "missing", dangling?,
  canonical?, dev?, ino? }` — the path itself, a symlink not followed;
  `dangling` on a symlink only; `dev` / `ino` of what it resolves to, on
  Unix only. Not-found is an answer; any other error raises.
- `coding.fork` is usable when the verify reads files that are not
  targets — tests, fixtures, a check script. A checkpoint records the
  targets only, so the fresh directory the fork demanded held nothing else
  and every verify in the child failed; and a directory the caller had
  filled with the rest of the tree was refused as already holding files.
  Now `repo` may be empty, absent, or hold a clone, worktree or copy of the
  parent's checkout: the fork writes the recorded targets into it and
  touches no other file, so the child's first verify runs on the restored
  targets and the caller's tree. Everything else is kept: `repo` is made
  when it is not there and resolved, it is refused when it is, lies inside
  or contains a parent's repo by string or by identity, and every target is
  checked before any is written. One check is added, because a copied tree
  can carry it: a target that is the parent's file at the path it was
  recorded under, under another name (a hard link, the same device and
  inode, as `cp -al` makes), is refused — a write through it lands in the
  parent's file. A hard link to a parent's file at another path is not
  caught; what else the caller copied in is the caller's.
- The summarising request `policy.compact` builds sends the run's tool
  history as prose. It used to carry the `tool_use` / `tool_result` blocks
  with no tools offered, and a model reading a history of calls continues it
  with a call it cannot make: Gemini answered with nothing [measured
  2026-10-02, gemini-2.5-flash, one recorded summary request sent again: 10
  of 10 empty as recorded; 10 of 10 empty with the tools offered and
  `tool_choice = "none"`; 5 of 5 `UNEXPECTED_TOOL_CALL` on the native
  endpoint with function calling mode NONE; 0 of 5 empty with the history as
  prose]. Offering the tools and forbidding the call does not help — what
  makes the model reach for one is the call blocks — so the fold rewrites
  them: a call as one line naming the tool and its input, a result as one
  line carrying it, text kept, reasoning blocks left out. The log keeps the
  blocks; only what the summarising beat sends changes. `compact_skipped`
  stays as the mark for a summary that still comes back empty.

### Security

## [0.41.0] - 2026-10-02

### Added

- `policy.room({ port, conf?, reserve?, result_share?, beat_share?,
  call_reserve? })` is the window as one value: the Port's profile read once,
  and the one division of it every window policy reads — `limit` and `held`
  for the prompt's side, `result_limit` for one tool result, `beat_budget`
  for one beat's results together, `reply(used)` for the reply's side,
  `thinking_stop(used, budget?)` for the reasoning, `count` / `count_text`
  through the Port, `split(used?)` as the value `policy.split` has always
  answered, and `limits_for_tools()` in the shape `std.fs.tool_specs{ limits
  }` takes. It is frozen like a device and checked where it is declared: a
  share outside (0, 1], a `beat_share` under the `result_share`, a reserve
  that leaves no room, a profile naming no window are errors at construction,
  in the caller's frame, before any beat. `policy.is_room(v)` tells one from a
  table. `window`, `tokens`, `result_cap`, `thinking_cap` and `room_note` take
  `room` in place of `{ port, conf, <their share> }` — one or the other, not
  both — and the older form builds a room of its own, so nothing a caller
  wrote changes; a caller that builds one room and hands it to every seam has
  the division stated once, which the five opts never did [the shape that
  found the gap, measured 2026-10-01: three reads in one beat, each under
  0.3 of a 5,952 limit, 6,534 together with the seed; no cap saw the sum].

- `policy.beat_cap({ room })` holds one beat's tool results together under the
  room's `beat_budget` (default half of `limit`). A binder like `repeat_cap`:
  bound to the session, it reads the results the beat now running has already
  recorded off the log — the kernel writes each pair as it runs, in response
  order — and answers the call that would cross the line `{ ok = false, reason
  = "beat_budget", tokens, used, limit, error }`, naming what this result cost,
  what the beat had taken, and what a beat may take, so the model asks again on
  its next turn. The first result of a beat is never refused by it alone
  (`beat_share >= result_share`). It goes outside `result_cap`: one result's
  own limit first, the sum over what that let through. `coding.run` installs
  it, with `beat_share` as an Exec knob (default 0.5, under `strict`, in
  `config`), and hands the room's `limits_for_tools()` to `std.fs.tool_specs`,
  so a read fits itself to the result limit and says where to resume instead
  of being refused whole — the mechanism `std.fs` has carried since 0.38 for a
  `policy.result_budget` that did not exist until this room did.

- `policy.compact({ at?, min_beats?, prompt?, fold })` answers the question a
  loop asks before a beat — is the window nearly full? — and the fold the one
  beat that writes a summary runs with. `due(session)` reads the window report
  `knl.beat` already records on every `llm_request` since the latest summary:
  `"dropped"` when the last fold left beats out, `"share"` when the last
  request took `at` of the fold's limit or more (default 0.8), nil below that
  and until `min_beats` beats (default 2) have followed the last summary. The
  fold is the caller's own with the instruction appended as the last user
  message and the tools left off: a summary is prose. Nothing here appends —
  the summarising beat is the loop's, and the `summary` event
  (`policy.shapes.summary`: the model's text and a ledger) is the loop's to
  append — and `policy.window{ from_summary = true }` is the reader: from the
  latest `summary` on, the request is the seed, the summary as one user
  message, and the beats after it, windowed as before. The summary's place in
  the log is the cut, so the summarising beat is behind it, and the log keeps
  every event. Every harness that runs long compacts this way past a share of
  the window [Claude Code, Codex, OpenHands, pi, Goose; surveyed 2026-10-01];
  what was missing here was the shape the module's rules allow, and this is
  it: three values in three seams, the loop between them. Between
  compactions the request's head does not move, which is also what keeps a
  provider's prompt cache warm — a window that only dropped beats moved its
  head on every beat once full.

- `policy.ledger({ track?, kinds? })` reads the facts of a run off the log —
  the beats and summaries so far, how many times each tool was called, the
  distinct values each tool was handed under the `track` keys (default
  `path`: the files read and edited), and for each `kinds` event (default
  `verify`) how many checks ran, how many passed, and what the last one said
  — as counts and names, never sentences, so there is nothing in it to
  disagree with the record. A summary is the model's account of its own run
  and the facts it most often loses are the ones it got wrong; the ledger goes
  beside the summary in the `summary` event and `window{ from_summary }`
  renders it under the summary, one line per fact (`policy.shapes.ledger`).

- `policy.room_note({ port, conf? })` ends every request with one line —
  `[window] 24984 of 32768 tokens used; 7784 left for the reply` — off the
  Port's count of the request and the split its profile gives, so the model
  can read less, edit now, or stop re-reading before it is told to. The
  sibling lane has sent this line since 2026-09-14; it is a filter like
  `thinking_cap`, reads no log, and appends after a tool_result batch rather
  than into one.

- `coding.run{ compact = { at?, min_beats? } | false }` folds the record into
  a summary when the window is nearly full, and it is on by default: before
  every beat the loop asks `policy.compact`, and when it answers the loop
  runs one beat with the summarising device (the same model and system line,
  the window's own fold, no tools), appends the `summary` event with
  `policy.ledger`'s facts — the files the `std.fs` tools were handed and the
  verify's answers — and every request after it is the seed, the summary and
  the beats since (`policy.window{ from_summary }`). `policy.room_note` ends
  every request with what it took of the window. `compact` is an Exec knob —
  `strict` requires it, the `config` event and `result.config` name it — and
  the result carries `compactions`, how many times the record was folded.
  The summarising beats come out of the same grant of beats, one per
  compaction. A summary that came back empty is not recorded; the loop
  appends `compact_skipped` (`policy.shapes.compact_skipped`) in its place,
  `compact` counts `min_beats` from that mark as from a summary, and the run
  goes on over the window it had [measured 2026-10-01 against
  gemini-2.5-flash over its OpenAI-compatible endpoint, window declared at
  8,000: three compactions in one run, each cutting the next request from
  ~5,200 to ~3,100 tokens by the Port's count, with the ledger naming the
  files read and edited and the verify's answers; 9 of 12 summary requests
  came back with 0 output tokens, which is what the mark is for]. The
  rendered summary says the ledger is newer than any state the task message
  describes [measured in the same run: after a compaction the model read the
  seed's red baseline as current while the ledger said the last verify
  passed].

- `agent.run{ compact = true | { at?, min_beats?, reserve? } }` is the same
  for the generic agent, opt-in: it needs `context_window` beside the model
  and the reply's room — `max_tokens`, or `compact.reserve` — and refuses the
  run otherwise rather than filling either in. With it, the device folds with
  `policy.window{ fit, keep_seed, from_summary }` and ends each request with
  the window line, the loop asks `policy.compact` before every beat, and a
  request that would not fit even compacted ends the run with `context:` as
  the error instead of the provider's 400.

### Changed

- `policy` is fifteen in seven files, and a room: `policy/compact.lua`
  (`compact`, `ledger`) joins `room` (which gains the room itself,
  `beat_cap`, `room_note` and `window`'s `from_summary`), `tools`, `carry`,
  `loop` and `shared`. The module header's "deliberately not here" no longer
  lists summarising a window: a loop asked for it, and it came in the shape
  the header requires — the policies read, the loop writes. The five window
  policies derive nothing of their own any more: the arithmetic that was
  three private functions each of them called is the room's, and
  `policy.split` is `room:split()` over a room built on the spot.

- `coding.run` builds one `policy.room` in `prepare` from `reserve`,
  `result_share`, `beat_share` and `call_reserve`, and hands it to the fold,
  the two caps, the stop point, the window line and the file tools. The
  three `{ port, conf, <share> }` wirings it had are gone; what each seam is
  sized by is written once. `agent.run{ compact }` does the same for the fold
  and the window line.

### Deprecated

### Removed

### Fixed

### Security

## [0.40.0] - 2026-09-29

### Added

- `policy.split({ port, conf?, reserve?, used? })` hands the window's split
  back as a value: `{ window, max_output, limit, held }` — the profile's
  window and the wire's cap (0 for none), the most a request may cost, and
  what `reserve` held back beyond the cap — with `room` beside them when
  `used` names what a request costs: the reply's side, `min(window − used,
  max_output)`. They are the same readings `policy.window`, `result_cap` and
  `thinking_cap` make for themselves, off the same profile through the same
  three functions, so a caller can log the numbers a run is sized by, check
  a conf before opening a session, or size something of its own against the
  split rather than a second guess at it. A reading, not a policy: it plugs
  into no seam and changes nothing by being called. The shape is
  `policy.shapes.split`.

- `policy.thinking_cap({ port, conf, call_reserve, budget? })` sends the
  reasoning's stop point with every request, and `coding.run{ call_reserve =
  N }` is the opt that puts it on a run. The model cannot see its room, and
  its reasoning comes out of the same allowance as the answer: a beat whose
  prompt has grown has less left for both, nothing in the conversation says so,
  and the tool call the model was about to make never gets written [measured
  2026-09-13 in a sibling lane: a prompt of 24,984 tokens in a 32k window,
  7,121 of them spent thinking, and the call that followed arrived as `{}`].
  The filter takes the reply's room — the window less the Port's count of the
  request, and no more than `profile.max_output` where the wire carries that
  cap — less `call_reserve`, capped by `budget` when the caller has one, and
  sends it as `request.thinking.budget_tokens`; under one token it sends
  nothing, since "stop after 0 tokens" is not a stop point. The room is read
  off the same profile `policy.window` splits the window by, through a
  `reply_room` beside its `request_limit`, so the split between prompt and
  reply is decided in one place; what the fold held back as `reserve` is not
  named to this filter and not subtracted again — it is that room. The conf
  has to turn reasoning on (`thinking = true`, or a table whose `enabled` is
  not false), and the filter refuses one that does not: the adapter reads a
  thinking table on the request as reasoning on, and the request's replaces
  the conf's, so a budget over a conf that asked for no reasoning would switch
  it on by itself. It reads no log and keeps nothing between beats — the room
  comes from the Port's own count of the request the fold has just built, which
  is the count the fold already asked for when nothing before this filter
  changed the request. No other harness sizes reasoning per request; the ones surveyed fix
  an effort for the run, and what varies with the remaining room is done
  provider-side where it is done at all. The evidence for doing it here is a
  sibling lane's [measured 2026-09-14: on a 32k window, the beats where the
  stop point fired still delivered their tool call, where the unbounded ones
  filled the window and delivered nothing]. It is opt-in and reaches the wire
  only on a dialect that takes a per-request budget — vLLM's
  `thinking_token_budget`; `llm_proto.openai` warns and sends nothing on the
  others, and Anthropic deprecated its own `budget_tokens` in 4.6.

- `coding.run{ seed = "names" }` seeds the targets by path instead of by
  content, and it is the default: the spec, then the list of files to edit,
  and the model reads the parts it needs with the read tool.
  `coding.seed(spec, targets, { mode = "names" })` is the same thing as a
  function; `seed = "full"` is every target whole and line-numbered, the shape
  the loop had before. Names is the shape every run in the sibling lane has
  taken since 2026-09-14 — the rework runs it judged correct (4 of 6), and a
  1,991-line target (2 of 2) that no window in that lane could have held whole
  — and the one published comparison prefers it too: a viewer-based agent
  measured whole-file seeding worst of its options (SWE-agent ACI, 12.7
  against 18.0 for a 100-line viewer). Full has no run behind it since the
  lane switched. `seed` joins the knobs `strict` requires a caller to state,
  and goes into the `config` record with the rest.

- `std.fs` has an `append` op, and `coding.run{ ops }` says which ops the model
  is handed. Appending is how a file too large for one reply gets written:
  `write` the first part, append the rest, one call at a time. Without it a
  model that runs out of room mid-file has nothing to continue with — it
  rewrites from the top and loses what it had, or leaves the file empty
  [measured 2026-09-17 in a sibling lane: a run said it would add its tests on
  the next turn, hit the window, and left a 0-byte file. In the one run of
  that task the lane later judged correct, the model's first write arrived
  without its content and was refused, the reply was cut, and the file was
  then written and extended by three appends; the other runs of the task used
  append as well and were still judged wrong — append got the file written,
  it did not get the task right]. The op reads and writes through the
  same primitives the other ops use, holds to the same `path_lock`, and refuses
  a file that is not there rather than creating one: the op that creates a file
  is `write`, and one call that either creates or extends is a call whose
  result the caller cannot predict. `coding.run{ ops = { read = "read", edit =
  { "search_replace", "write", "append" } } }` picks the tool set; the default
  is `{ read = "read", edit = { "search_replace" } }`, the two tools the loop
  has always handed out. Every edit op is path-locked to the targets, every one
  counts toward the edits a run has landed, and every one resets
  `policy.repeat_cap` — what makes an old read new again is the file having
  changed, and any of them changes it. The system line names the edit tools it
  was given, an op `std.fs` does not have is refused by name, and `ops` joins
  the knobs `strict` requires a caller to state.

- `policy.require_args()` refuses a tool call whose required arguments did not
  all arrive, before the handler runs: `{ ok = false, reason =
  "argument_missing", missing = <key> }`, naming the argument and saying where
  a call like that comes from. A reply that runs out of room stops wherever it
  had got to, and that may be the middle of a call's arguments — the call
  reaches the tool with a `path` and no `content`, and the tool answers in its
  own vocabulary for a field it found missing, which says nothing about the
  reply having been cut [measured 2026-09-17 in a sibling lane: five `fs_write`
  calls arrived with no `content` and three of them drew no word about it, so
  the model sent the same shape again]. The check is on the arguments rather
  than on `finish_reason`, because the servers do not fill that field reliably
  — vLLM reports a call cut at the output ceiling as a whole one — and nothing
  is retried or repaired: re-sending on the harness's own initiative is the
  loop other harnesses report. A tool declaring no `required` list is handed
  back as it is. `coding.run` wraps its tools with it, outermost of the three:
  a call that arrived without its arguments is not a repeat of anything and has
  no result to measure. Beside it, a beat whose answer stopped at the output
  limit (`stop_reason` = `max_tokens` / `length`) is no longer read as the
  model declaring it is done, and the next request carries the fact as one
  harness line.

- `coding.config_of(opts, resolved)` and `coding.result_of(st, max_iters)` are
  the two halves of a run that were built inline: what the run was configured
  with — every knob with its value and whether that value came from the
  `caller`, this module's `default`, or was `discovered` by asking the port —
  and the result the run answers with. Both are functions of their arguments,
  so what a `config` event will say, and what a given end state reports, can be
  checked without opening a session.

- `knl.shapes.tool_spec` declares what a tool is — its name, what the model is
  told about it, its input schema, and the function that runs it. That triple
  was written three times and nowhere declared: `std.fs.tool_specs` answers
  with it, `knl_adapter.tools` takes an array of it, and a device's map holds
  it under the name. Now the kernel owns the one declaration and the other two
  are projections of it — a device's entry is the spec minus the name its map
  keys on, and `knl_adapter.shapes.tool_decl` (what a provider is shown) is the
  spec minus the handler, both taken from its fields rather than restated.
  `knl.device` checks each entry against that shape instead of a hand-written
  reading of it beside it, so a tool with no handler, or one whose handler is
  not a function, is refused where the device is built and the message names
  the tool.

- `coding.run` splits its opts by where a value comes from, and refuses to
  start without the ones it cannot answer. Three facts about the model are
  tripwires rather than defaults, because a default here is a number invented
  about somebody else's server: the reply's room (`llm.conf.max_tokens`, the
  cap the wire carries, or the new `reserve` opt, the tokens the fold holds
  back when no cap is sent), the window (`llm.conf.context_window`, or a port
  whose profile can ask its server — asked up front now, so the refusal comes
  before the baseline verify rather than out of the fold a command later), and
  the reply's seconds (`llm.conf.timeout`, the line `agent.run` already draws).
  All three are checked together and the refusal names each missing one and
  the opt it goes in. `thinking`, the sampling knobs and `reasoning_effort` are
  not tripwires: absent, they are not sent, and the server's own default
  stands. The loop's own policy — iterations, turns, the verify's timeout
  curve, the caps, `done` — keeps every default it had, and `strict = true`
  gives those defaults up: each such knob must then be named by the caller,
  and the run refuses while any is not, listing all of them at once. `strict`
  is a lever the top level pulls on itself and is never read from the
  environment here, for the reason rustc has `--cap-lints`. What a run was
  configured with is written into the record as one `config` event and handed
  back as `result.config`: every knob with the value it ran at and where that
  value came from — `caller`, `default`, or `discovered` for a window a port
  asked its server for — so what a run did is read off its own log instead of
  reconstructed from the caller's source.

- `policy.window{ fit = { reserve } }` holds tokens back for the reply. The
  limit a fitted window measures against is the context window less
  `profile.max_output`, so a port that sends no answer cap leaves the whole of
  it to the request: the fold fills it with prompt and the model has nowhere
  left to answer [measured 2026-09-13 in a sibling lane: in=32,718 / out=50
  for two beats in a row]. `reserve` is a whole number of tokens held back
  beyond what the wire's cap already covers — `max(0, reserve - max_output)`,
  so a reserve at or under a cap that is there holds nothing extra — and a
  reserve leaving the request less than one token raises rather than sending a
  window of nothing. The fold's report says how many were held (`reserve`)
  beside the number the candidate was measured against (`limit`), and the
  predicate `fit` hands back is held against that same number. Absent, the
  window is the one it was.

- A `coding.run` ends when the model says it does, and a green verify alone no
  longer ends one. The verify passing is one fact and never the whole of it: a
  spec spanning a function and the test it asked for goes green on the part
  that had to compile while the test is not written yet [measured
  2026-09-11/12: of 9 runs, the 4 that landed a single edit converged on a
  green before any test existed]. `done = "declare"` — the default, so a
  caller that says nothing gets it — ends a run when the model answers WITHOUT
  a tool call while the verify is green and an edit has landed. `done = "plan"`
  adds a `plan` tool: the model first files the steps it will take, each with a
  shell command that exits 0 once that step is done; the harness runs every
  check after each iteration and hands the results back as facts, and the run
  ends only when all of them pass as well. `check_timeout` is the seconds one
  such check may take, and is required in that mode. The result says which mode
  ran (`done`) and, in plan mode, what the checks came to — `plan =
  { total, passed, filed, failing }`, where `failing` names the checks still
  red when the run ended rather than leaving a caller with a count.

- A failed `fs_search_replace` says what is actually there. "Not found" on its
  own was the one failure a model could not act on: it said the guess was
  wrong without saying what the file holds, so a model that believes the code
  reads one way re-sends the same belief [measured 2026-09-11: one run sent
  `collect::<Vec<u32>>()` four times; the file held what the model itself had
  written two edits earlier, and it took narrowing the read twice and six
  attempts to copy it]. The sibling failures already did better —
  `search_ambiguous` returns the match count, `result_too_large` the size and
  the limit — and this closes the last one. The result now carries the point
  where the search stopped agreeing with the file and the file's own text from
  there, in the shape the search tried to name; when not even the first line
  occurs, the line sharing the most identifiers with it, which is the case a
  model working from a paraphrase of the seed lands in. An edit whose `{` minus
  `}` count differs from what it replaced is reported as well, so a snippet
  appended after a block without its closing brace is answered by the tool
  rather than by the verify two iterations later.
- `std.fs.tool_specs` / `register_tools` require `opts.allowed`. Which tools a
  model is handed is the caller's decision and nobody else's; a default meant a
  caller that said nothing still got a surface someone else picked, and then had
  no way to know what its model was holding. The old default `{"read","edit"}`
  handed out the line-addressed edit in particular, which a loop then
  compensated for by telling the model in prose which tool to call — and a
  spec's own "read this file first" was overridden that way [measured
  2026-09-12]. There is no opt-in tier any more either: `write`, `rollback` and
  `search_replace` sit beside the other two, named or absent.

- The Lua half of the `std.fs` / `std.ts` / `std.sql` / `std.kv` bridges is an
  embedded module rather than a source file compiled into one call site.
  `fs_tools` / `ts_tools` / `sql_tools` / `kv_tools` now live under
  `blocks/lib/`, each bridge `require`s its own by name after registering the
  Rust half, and the require path answers the way it does for every other
  module: a project's `.agent-block/lib/fs_tools/` wins, the embedded source is
  the fallback. So `agent-block vendor fs_tools` changes which file operations a
  model is handed, under what names and locked to which paths, with no install
  in between. A VM with no require registry — a unit test's bare `Lua::new()` —
  still gets the embedded source directly; only "module not found" falls back,
  so a syntax error inside a project's copy is reported rather than silently
  replaced.

- A module vendors with its specs. `vendor policy` writes
  `.agent-block/lib/policy/spec/*.lua` beside `init.lua` — the same mlua-lspec
  specs that check the embedded module — and `lua-spec-runner --project <dir>`
  (`just test-lua-project <dir>`) runs a project's vendored specs with its
  `.agent-block/lib/` first on the require path, so the copy that was edited is
  the one they check. `--list` shows the count (`policy (spec/: 11)`). The
  specs are listed by `build.rs` from the tree (`blocks/{,lib/}<module>/spec/`),
  not by hand; the lspec fixtures for `agent`, `coding` and `llm_proto` moved
  from `tests/fixtures/` into those `spec/` directories, and `lua-spec-runner`
  looks in both `blocks/<name>/spec/` and `blocks/lib/<name>/spec/`.
- `-p/--project` reads `AGENT_BLOCK_PROJECT` from the environment, so a fixture
  suite (`AGENT_BLOCK_PROJECT=<dir> cargo test -p agent-block`) can be pointed at
  a project's vendored copies. An explicit `-p` still wins.

- `agent-block knl sessions [--after <ID>] [--limit <N>] [--store <PATH>]` and
  `agent-block knl backup --to <PATH> [--store <PATH>]`: the two questions a
  reader outside the host could not ask of a kernel store. `export --session`
  needs an id, and the only listing of a store's sessions was
  `knl.views.sessions`, which is Lua running inside the host; `sessions` is
  that listing as JSON Lines, `{ "session": <id>, "head_seq": <n> }` one
  record a line, paged by an exclusive cursor (the last id printed is the next
  call's `--after`, and the default limit is 1000). It reads the stream
  counter rather than the events, so it is the truth of which sessions exist
  rather than of which still hold rows. `backup` copies a store that something
  is writing to, which `cp` is not: in WAL mode the `-wal` file holds
  committed pages the main file does not yet, and a copy taken between two
  writes can carry half a transaction. The copy is the whole file taken in one
  step under one read transaction, so it opens as an ordinary kernel database
  and `export --store <copy>` reads it; the destination must not exist, and a
  path that already holds something is refused rather than overwritten. Both
  resolve `--store` the way `export` does and fail the same way — one line on
  stderr and exit 1 — except that an empty listing is an answer rather than a
  failure.

  Three other additions of the release are deliberately not taken.
  `archive_then_retain` and its `Sink` would need a retention policy this
  project has not decided — when a run's log may go, and where it goes first —
  and the door stays open upstream for when it does. `ProjectionRunner::follow`
  has nothing to run: the kernel builds no eventsdb projections. And
  `Filter::stream_prefix` selects nothing meaningful here, because this
  kernel's session ids are UUIDs.

### Changed

- The two consumers, `agent` and `coding`, are written in Teal and live
  under `blocks/lib/` with every other embedded module
  (`blocks/lib/agent/init.tl`, `blocks/lib/coding/init.tl`). They were the
  last embedded modules in Lua, and they sat where `htl check` could not
  see them: the checker reads the modules under `blocks/lib`, and a block
  at `blocks/<name>/` belongs to none of them. Nothing changes for a
  caller — `require("agent")` and `require("coding")` answer the same
  tables, `agent-block vendor agent` still writes `lib/agent/init.lua` (the
  Lua the binary embeds, as for every Teal module), and `inspect_tools`
  reports the same two blocks. Both take one shape now, stated in the code
  rather than the header: `prepare` takes the opts to a `Run` — for `agent`
  the provider, the MCP servers connected and every tool source bound into
  one map; for `coding` the tripwires, the targets, the fs tools locked to
  them, the seed, the system line and the seams — `run_loop` drives the
  beats, and `result_of` reads what it answered into the result callers
  have always read. `host_types.d.tl` declares what the two read of the
  host that nothing had declared: `tool.call` / `tool.schema`, the `mcp`
  functions, and `std.fs.tool_specs`. `policy.require_args`'s published
  type takes its opts as optional, as the function always did.

- The kernel's shapes are a sub-module, `knl.shapes` (`blocks/lib/knl/
  shapes.tl`). `knl/init.tl` held the code and, in the middle of it, a
  thousand lines of data — every public contract as an lshape and the
  registry that names the shape of each export. The data reads nothing of the
  code's, so it is in a file of its own now, required by `init.tl` and
  published as `knl.shapes` unchanged: a caller reads `require("knl").shapes`
  as before and the 33 keys are the ones they were. What is visible from
  outside is `agent-block vendor knl`, which writes `lib/knl/shapes.lua`
  beside `lib/knl/init.lua` as it writes every module with its sub-modules,
  and the spec runner, whose freshness check reads every `.tl` beside a
  module's `init.tl` rather than that file alone. `fs_tools.tool_specs` is
  one builder per op behind a `<total>` map and a context built once, from a
  single 725-line function, and answers the same specs in the same order.
  The Lua specs stand in for the `knl` bridge with one fake,
  `knl/spec/fake_bridge.lua`, where four carried their own; a spec of the
  fake pins what it mirrors.

- `knl` is written in Teal, and its declaration is the module. The kernel was
  the last of the embedded modules still in Lua, typed for the ones above it
  by a hand-written `blocks/lib/knl.d.tl` that a drift test held to the
  module's exported names. The records that file declared — `Session`,
  `Device`, `Request`, `Outcome` and the rest — are in `blocks/lib/knl/
  init.tl` now, beside the module's table and aliased into it with `type X =
  X`, so `kernel.Session` still names the type from a module that requires
  this one and the two can no longer say different things: Teal holds the
  module to its own record at build time, which is what the declaration was
  standing in for. They are declared BESIDE the table rather than inside it
  because a record nested in the module record is a KEY of it in the
  generated Lua, and `knl/spec/api_spec.lua` walks those keys — every export
  must have a registry entry. `knl.d.tl` is gone, and the drift test now
  reads the module's own record, which is a tighter check than before: the
  four `Outcome` constructors the old declaration left out are declared now.
  The bridge's types come from `knl_types` through a `local type` import, so
  the kernel's load-time requires are the one they have always been
  (`lshape`) — a hard `require` would raise in the VMs that have no
  `knl_types`, which is the case the registry's `pcall` fallback exists for.
  Nothing a caller sees moved: `require("knl")` answers the same table with
  the same exports, `knl.shapes`, `knl.views` and `knl.Outcome` hold the same
  names, and every spec runs unchanged against the Lua Teal generates. One
  local function was renamed on the way — `record`, which appends an event
  through the dev-mode contract, is `record_event`, because `record` is how
  Teal spells a type declaration and a local cannot take that name.

- `just gen` regenerates every file in the tree a generator owns, and `just
  check` runs it first: `gen lint test test-lua check-tl test-tl`. Two files
  are rendered from Rust — `blocks/lib/knl_types.d.tl` for the checker and
  `blocks/lib/knl_types.lua` for the two runners with no host — by the test
  that also pins them byte for byte, which writes instead of comparing under
  `AGENT_BLOCK_WRITE_DTS`. Nothing in `check` had ever run it, so the gate
  could only REPORT that one of them was stale and leave the person to
  remember a `cargo test` incantation. With the generator first the run
  converges from any starting state — stale, hand-edited or clean all end at
  the same bytes — and a second `just check` changes nothing. The paths are
  one `generated` variable in the justfile rather than a list per consumer.
  It converges only because the formatters leave those two alone, which is
  what the `.styluaignore` entry is for: `stylua` reformatting one after the
  generator wrote it is what put `just lint` and `cargo test -p
  agent-block-core` at odds in the first place.

- `.githooks/pre-commit`, tracked and opt-in, refuses a commit whose generated
  files disagree with their generator: it runs `just gen` and stops if that
  changed anything, naming the recipe that settles it. `just hooks` points
  `core.hooksPath` at the directory; nothing installs it for you, because
  `core.hooksPath` is a setting in your own clone. `git commit --no-verify` is
  the way past it, for the commit that is changing the generator itself.

- The host's globals are declared in one place, `blocks/lib/host_types.d.tl`,
  and a module written in Teal states none of its own. It used to write the
  pair — `local host = require("host_types")` and then `global std: host.Std`
  — and a project's own `.tl` was told to do the same; now it requires the
  file and the globals come with it. `std`, `tool`, `sh`, `http`, `mcp` and
  `log` are declared there against the records already beside them, and the
  `knl` syscall bridge with them, loose (a map of syscalls) for the reason
  `Mcp` is loose: naming its vocabulary would have the file read `knl` back.
  The reason it has to be one place is a checker one and is written at the
  declarations: a `global` declared in a `.tl` that other modules REQUIRE
  splits that module's record types, so two consumers in one check run each
  get their own `knl.Session` and a value cannot pass between them [htl
  0.8.0]. Nothing at run time changed — a declaration generates no code, the
  globals are still the host's, and a spec can still install a fake `std`
  before requiring the module.

- `policy` is one module in five files. `blocks/lib/policy/init.lua` had
  grown past three thousand lines, and it is now the door — the header, the
  eleven gathered by name, `policy.shapes`, the api registry and its dev-mode
  gate — over four files grouped by what their policies read: `room`
  (window, tokens, result_cap, thinking_cap — the ones that size against the
  model's window, and the one split of it they share, `request_limit` for the
  prompt and `reply_room` for the reply), `tools` (repeat_cap, require_args —
  the ones that wrap the device's tools map), `carry` (the one filter that
  reads the log) and `loop` (verdict, stagnation, retry, escalate — what the
  loop asks between beats); `shared` holds the defaults, the log readers, the
  contract prelude and the shapes more than one file hands out. Nothing a
  caller sees moved: `require("policy")` answers the same table with the same
  eleven exports and the same `shapes`, every spec runs unchanged against it,
  and `agent-block vendor policy` copies the six files as one module
  (`policy.<name>` is how a sub-file is named, as `llm_proto.openai` is). The
  every-module fixture counts twenty-seven embedded names where it counted
  twenty-two.

- `coding.run` seeds the targets by name unless told otherwise: `seed`
  defaults to `"names"`, where the loop had always handed every target over
  whole and line-numbered. A caller that wants the old shape says `seed =
  "full"`. `coding.seed` the helper is unchanged — its `mode` left nil still
  reads as `"full"` — the default moved on the loop alone. The reasons are
  under Added, with the opt.

- The `coding` loop's state is one table and its steps are plain functions.
  `coding.run`'s implementation held its state in a dozen mutable locals that
  a dozen nested closures read and wrote: the `plan` tool handler wrote the
  steps into a local, the verdict's `changed` read an edit counter the loop
  moved, the `Outcome.match` arms smuggled the answer out through a sink table
  and recorded a failure by side effect, and the run's own result was built
  inline around an immediately-invoked function. What a step touched could
  only be learnt by reading everything above it. The loop now holds one `st`
  table with every moving field named and initialised in one place, and each
  step is a module-level function of its arguments — `run_verify`,
  `run_checks`, `edits_in`, `failing_of`, `beat_outcome` (whose arms return
  the answer, or the reason there is none, instead of writing it somewhere),
  `run_iteration`, and the two below. `coding.run`'s behaviour is unchanged,
  and is now covered end to end: four tests drive the real binary and the real
  bridges against a scripted in-process model — the model declaring on a green
  verify, a green that does not end the run while tools are still being
  called, `done = "plan"` ending when every filed check passes, and the
  tripwire that refuses a run naming the reply no room.

- The four bridge tool modules are libraries, and the bridge does the wiring.
  `fs_tools` / `kv_tools` / `sql_tools` / `ts_tools` were still the scripts
  they had been before they moved under `blocks/lib/`: each assigned onto
  `std.fs` / `std.kv` / `std.sql` / `std.ts` as a side effect and returned
  nothing, so `require("fs_tools")` answered `true` and the delegation idiom
  the README gives for every other module — `local base =
  require("embedded.fs_tools")`, wrap what it answers — had nothing to wrap.
  Each now ends with `return M`, like every other embedded module, and the
  bridge installs the functions that table holds onto `std.<x>` after
  `require` has found it. A vendored copy is installed the same way, and
  through its `__index` chain as well, so a copy that wraps one function and
  inherits the rest is whole on both sides: `std.fs.tool_specs` is the
  wrapper, `std.fs.register_tools` is the base's. A copy still written the old
  way is refused by name, with the command that rewrites it, rather than
  leaving the tools silently missing.

  Each module publishes its opts contract as data under `M.shapes` and asserts
  it in dev beside the refusals it already had — the hand-written ones stay,
  and stay loud in both modes, because a caller that omits `allowed` omits it
  in production too. Each has a spec of its own now
  (`blocks/lib/<name>/spec/`), and one e2e test holds the whole set to the
  rule: every embedded module answers a table, under its own name and under
  the `embedded.` alias.

- The OpenAI adapter sends no answer cap when the caller names none, and
  `profile` answers `max_output = nil` to match. The server's own limit is then
  the window less the prompt, which is the cap a self-hosted model actually
  has; the 4,096 this adapter used to invent was a second, smaller one, and it
  was the one that cut replies [measured 2026-09-12: 103 of 415 beats ended
  mid-reasoning without reaching a tool call, 26 of them at exactly 4,096. The
  server was vLLM, which has only `--max-model-len 32768` and treats a request
  with no `max_tokens` as asking for the whole remainder]. The generic backend
  no longer fills the field either — `max_tokens` is the request's or the
  conf's, or absent. The knl_adapter's openai Port therefore declares no
  `default_max_output`, so a fold sized by the profile holds nothing back for
  room the wire never asked for. A conf that names `max_tokens` is unaffected.

  The Anthropic adapter still sends one, because `max_tokens` is a required
  field of the Messages API, and its module says why rather than sharing a
  constant that reads as a policy. `profile` reports the model's own maximum
  as `max_output_limit` for a caller that wants to raise the cap.

- `agent.run` requires `timeout` and `max_iterations`, and passes `max_tokens`
  through as named or not at all. The line is whether the caller knows the
  value and the module cannot: how long this model's reply may take and how
  many beats the run is granted are the run's — the 120 and 20 that stood in
  for them were the same second ceiling as the 4,096 above, under other names.
  A run that names neither answers `ok = false` saying which, as it does for
  a missing prompt. What stays in the module is what a caller has no basis to
  choose: the retry curve after a transport or API error, the stagnation and
  repeat thresholds, the verify timeout read off the log.

  `job.toml` requires `timeout` and `job.tick` requires `max_runs` on the same
  line: how long its block may run is the job's to say, how many runs the host
  carries is the manager's (`agent-block serve --max-runs`, which it already
  passed).

  `ScriptSource::DefaultAgent` carries an `AgentProfile` — provider, endpoint,
  model, timeout, beats, answer cap — since the embedded invoker has no other
  place to be told what the run is granted. The profile has no `Default`; it
  is injected as `_AGENT_PROFILE` and passed to `agent.run` whole.

- The kernel's event store is eventsdb 0.6.0, and nothing in that release
  breaks a caller — every entry is an addition, and the one type that grew a
  field is `#[non_exhaustive]` — so the move is a version and the two
  subcommands above. What it gives us is the two things a caller could not
  build from outside: a log that is open and being written to can be copied
  consistently, and the store itself can now be watched. The `tracing` feature
  is on, which is `dep:tracing` and nothing else — the spans are at `debug`
  and the events at `trace`/`warn`, and this binary's subscriber defaults to
  `info`, so it costs nothing at the default level. What it shows is what a
  wrapper around the call cannot see, because it is inside the call: how long
  the write lock was held, which batch a projection took, whether a
  subscription woke on the commit channel or on the poll.

- `AGENT_BLOCK_LOG_SPANS=1` turns every span's close into a log line. Most of
  what the store reports is a span with no event inside it — the fields and
  the duration are the whole of it — and the default formatter prints events
  only, showing the spans around them as context, so those paths were silent
  at any filter level. With the switch on they read as
  `eventsdb.append{stream=… count=1 position=42}: close time.busy=27µs`, so
  the two halves together are
  `AGENT_BLOCK_LOG_SPANS=1 RUST_LOG=eventsdb_sqlite=debug`. It is off by
  default because it is every span in the process, this binary's own
  included.

- `mlua-pkg` is 0.11 (was 0.9). The `Registry` / `Resolver` / `FsResolver` /
  `MemoryResolver` surface `host.rs` builds the `require` chain from is
  unchanged between the two, so nothing in the chain moved; what the bump
  buys is a resolver written against the current trait — the one a Teal
  (`.tl`) resolver implements — being something the same `Registry` can hold,
  which is the first step of typing `blocks/lib`.

- `htl` 0.7 is a dependency of `agent-block-core`, with default features
  off and `macros` / `pkg` / `dts` on: `include_tl!` for a module written as
  `.tl`, the resolver that puts one into the `require` chain, and the
  `.d.tl` a `#[host_module]` declares. Nothing uses it yet — this is the
  graph being proven before a module moves. What it proved: mlua stays one
  copy at 0.12.1 with `error-send` joining its features, and the batteries
  compile under that; the second `mlua-batteries` (0.7) the proc macro
  pulls is host-side only, so one `std.*` registers into a state, not two.

- A module may be written in Teal. Every filesystem tier of the `require`
  chain (`script_dir` > `.agent-block/lib` > `lib` > `$AGENT_BLOCK_HOME/lib`)
  now has a Teal resolver ahead of its Lua one: `name.tl` (or `name/init.tl`)
  is type-checked and generated at the `require`, `name.d.tl` beside a
  `name.lua` types the Lua without replacing it, and a type error in a `.tl`
  refuses the `require` — named with file and line — rather than falling
  through to a copy in a lower tier. The checker is compiled into each VM at
  start (`Htl::from_lua`; the cost is traced at debug as `htl checker
  attached`). What a `.tl` can require is what has a `.tl` or `.d.tl` the
  checker can see: the embedded modules have none yet, so a `.tl` that
  requires `knl` or `policy` is refused with `no type information for
  required module` until their declarations land. `just check-tl` (in
  `just check`) runs `htl check --strict` over `blocks/lib`, with
  `crates/agent-block-core/htl.toml` naming the require root; `just test-tl`
  runs `htl test` there, outside `check` until the first `*_test.tl` exists.

- `mcp_tools` is the first embedded module written in Teal
  (`blocks/lib/mcp_tools/init.tl`, embedded through `include_tl!`): the same
  two functions with the same behaviour, typed — `tool_decl` over a `Tool`
  record with both spellings of the schema key, `result_text` over `Block`s
  — and a type error or an htl lint in it is now a `cargo build` error. What
  the host embeds and `vendor` writes is the Lua Teal generates, which
  carries no comments; the module's own words are in the `.tl`.
  `blocks/lib/host_types.d.tl` is where a Teal module learns the shape of
  the globals the host owns (`std`, so far only `json.encode`, growing with
  each module that moves): `global std: host.Std` is a declaration that
  generates nothing, so the global stays late-bound and a spec can still
  install a fake before requiring the module. `host_types.lua` beside it is
  the run-time half of that `require`, an empty table, embedded like any
  other entry. `lua-spec-runner` takes a Teal module's Lua from the binary
  that embeds it (`agent-block vendor` into `target/lua-spec-runner/`), so
  `just test-lua` builds `agent-block` first; `just lint` runs `htl fmt` over
  `blocks/lib` beside stylua.

- The Lua half of the four bridge tool modules is written in Teal —
  `sql_tools`, `kv_tools`, `ts_tools`, `fs_tools` (`blocks/lib/<name>/
  init.tl`), embedded through `include_tl!` both in `EMBEDDED_LIBS` and in
  each bridge's fallback (`bridge/{sql,kv,ts,fs}.rs`). The same tools with
  the same behaviour, typed: an `Opts` record per module, one `Input` shape
  its handlers share, one `Def` per op, and `M.shapes.*` as `lshape.Schema`;
  `fs_tools` types its helpers (`diverges_at`, `nearest_line`,
  `line_edit_for`, `fit_lines`) and what `tool_specs` answers (`Spec`).
  `blocks/lib/lshape.d.tl` declares the vendored validator for the checker
  — the `t` DSL and `check` — without touching the upstream copy beside it;
  a tool module keeps its tolerant `pcall(require, "lshape")`, and the
  bridge's bare-VM fallback answers `require("host_types")` from
  `package.preload` before running the source (`bridge/mod.rs`).
  `host_types.d.tl` grows `std.sql` / `std.ts` / `std.fs` / `std.kv.list`
  and the `tool` bridge. The 42 specs of the four modules pass against the
  generated Lua.

- `agent-block vendor` ends the copy it writes with a newline. The
  hand-written sources did; the Lua Teal generates for a module does not,
  and a copy that ends mid-line is one whose last line cannot be spliced
  after — the `function M.x() … end` a project adds before `return M`.

- The Teal checker is a state of its own (`Htl::new` +
  `Htl::with_checker_lua`), and the VM that runs scripts holds only the
  runtime half: a script cannot `require("tl")` and reach the compiler, and
  the checker's search path — what a `.tl`'s `require` is resolved against —
  is no longer the VM's `package.path`, so a plain `.lua` resolves exactly
  as before. The declarations the binary carries (`host_types.d.tl`,
  `lshape.d.tl`) are written at start to a directory under the temp dir
  named by their content (`agent-block-dts-<version>-<hash>/`) and put on
  the checker's path, last: a project's `lib/foo.tl` can `require
  ("host_types")` and `global std: host.Std` against the binary that runs
  it, which before was a type error and a refused `require`. A project's
  own `htl.toml` is applied to the checker too, as `htl check` applies it:
  `[check] paths` is where a project declares the modules the host supplies
  at run time. And every embedded name is in `package.preload` (answering
  `embedded.<name>`), which is where htl looks for a module the host
  provides: a `.d.tl` on its own in a tier — `lib/knl.d.tl`, put there to
  type a project's `.tl` against the kernel — makes the Teal resolver step
  aside instead of answering with its declaration-only stub, and the
  embedded module answers. `e2e_teal_lib.rs` pins each of these, and
  `e2e_host_types_drift.rs` holds `host_types.d.tl` to the host: every
  function it declares on `std.*` / `tool` / `log` is one the VM registers.

- `fs_tools`' `read` no longer raises on a `limit` that is not a number.
  The move to Teal had floored `tonumber(input.limit)` without the nil
  check, so `limit = "all"` from a model raised `bad argument #1 to
  'floor'` where the Lua module had read the whole range; it reads the whole
  range again. A fractional `limit` is floored (2.5 lines was never a
  thing).

- The first `*_test.tl` (`blocks/lib/mcp_tools/spec/mcp_tools_test.tl`,
  `htl test`), and `just test-tl` is in `just check`. `lua-spec-runner`
  refuses a binary older than a `.tl` it would take the Lua from, and skips
  the vendor step under `--project`.

- The Teal modules carry htl's markers where they apply. `---@struct` on
  every record a module builds whole — `mcp_tools.Decl`, each tool
  module's `Def` and `Shapes`, `fs_tools.Spec`, and `Tool.Meta` in
  `host_types.d.tl` — so a literal short of a field is reported where it
  is written, not found at the first call; `---@nilable` on `std.kv.get`
  and `std.ts.last`, the two host functions that answer nil, so indexing
  their result directly is reported. What comes from outside — a caller's
  `Opts`, a model's `Input`, MCP's `Tool` and `Block` — stays unmarked:
  every field of those may be absent, which is the fact, and the loud
  refusals that name a missing one stay in the code.

- `job` is written in Teal (`blocks/lib/job/init.tl`, embedded through
  `include_tl!`): the same four — `read` / `tick` / `run` and the records
  they write — with the shapes named. `Decl` is `---@struct` with `every` /
  `prompt` / `context` as `---@optional`, which is exactly what `decl`
  promised in prose; `Facts`, `Plan` (`Start` / `Skip`), `Config` and
  `RunResult` are built whole and say so; a `Session` record is what `job`
  asks of the kernel's session (`append`, `query`), and a spec's fake
  answers the same two. `host_types.d.tl` grows `sh` (`exec` with its
  `ExecResult` / `ExecOpts`, `kill`), `std.time.now` and `std.fs.read`.
  The 40 job specs pass against the generated Lua, and `job_test.tl`
  (`htl test`) holds the pure half — `duration`, `decl`, `tick`.

- `llm_proto` is written in Teal, the two adapters with it
  (`blocks/lib/llm_proto/{init,openai,anthropic}.tl`, embedded through
  `include_tl!`): the same wire format, transport and parse, with the
  vocabulary as records. `Spec` names every field an adapter reads, in one
  place; `ToolChoice` / `Thinking` / `Classified` / `Wire` / `Usage` /
  `Profile` / `Health` / `Result` are `---@struct` with their optional
  fields marked; `Decoded` is what a parse answers and `Adapter` what both
  dialects are. The wire bodies stay `{string:any}` — they are JSON, and
  the provider's. `host_types.d.tl` grows `http` (`request` with
  `RequestOpts` / `Response`), `std.env` (`get` nilable, `get_or`),
  `std.task.sleep` and `std.json.decode`. The 117 llm_proto specs pass
  against the generated Lua, and `llm_proto_test.tl` (`htl test`) holds
  the pure half — the two normalizers, `classify_error`, `retry_delay`,
  `health_of`, `server_root`, `estimate_tokens`.

- The kernel is declared for the checker, so a module written in Teal can
  `require("knl")`. Two files. `blocks/lib/knl_types.d.tl` is generated:
  the syscall types `bridge/knl.rs` declares (schema-bridge IR) rendered as
  Teal — a record per object, an enum per closed set, a type alias for the
  rest, a field's own object nested and named after it — by the same
  source the lshape `knl_types` module comes from, so the two cannot
  disagree. The tree holds a copy for the checker at `cargo build` and in
  CI, a test pins it to the renderer (`AGENT_BLOCK_WRITE_DTS=1` regenerates
  it), and the host hands the checker its own render at start beside
  `host_types.d.tl`, so a project's `.tl` is checked against the binary
  that runs it. `blocks/lib/knl.d.tl` is hand-written while `knl` is Lua:
  the module's exports — `open` / `resume` / `session` / `device` / `beat`
  / `fold` / `error` / `api` / `views.*` / `export` — the `Session` the
  kernel's userdata is, `Device`, `DeviceConfig`, `OutcomeValue`, and
  `shapes` as lshape schemas; `e2e_knl_decl_drift.rs` holds every declared
  name to what `require("knl")` exports.

- `supervisor` is written in Teal (`blocks/lib/supervisor/init.tl`,
  embedded through `include_tl!`), the first module checked against
  `knl.d.tl`: `child` / `parallel` / `merge` with the same contracts, typed
  — `ChildOpts` / `ChildBudget` / `ChildEntry` / `ParallelOpts` /
  `MergeOpts` as what a caller writes, `Slot` (`---@struct`) as what a
  sibling's place in `parallel`'s answer holds, `ApiArg` / `ApiEntry` as
  the registry's form, and the query options a merge freezes as the
  kernel's own `QueryOpts`. `host_types.d.tl` grows `std.task.scope` /
  `with_timeout` and the `Scope` a body spawns into; `lshape.d.tl` grows
  `t._internal`. The 55 supervisor specs pass against the generated Lua,
  and `supervisor_test.tl` (`htl test`) holds the refusals a call meets
  before a child is opened. Two things the move settled for every module
  after it: a record a module needs only for itself is declared beside
  `M`, not nested in it — nested, it is a key of the module table, and a
  spec that holds that table to the registry sees an export — and the
  tree now carries `blocks/lib/knl_types.lua`, the lshape module the host
  builds at start, rendered by the same generator and pinned by the same
  test as `knl_types.d.tl`: `htl test` and `lua-spec-runner` have no host
  to build one, and the kernel's tolerant `pcall(require, "knl_types")`
  otherwise met htl's declaration-only stub and raised at its first index.

- `policy` is written in Teal, all six files (`blocks/lib/policy/
  {init,shared,room,tools,carry,loop}.tl`, embedded through `include_tl!`):
  the eleven policies and `split` with the same contracts, typed. Every
  factory's opts is a record beside the file that owns it; `shared`
  declares what the six share — a stored `Event`, a `BeatRecord`, a
  `ToolPair`, the registry's `ApiArg` / `ApiEntry`, and the `Port` /
  `Profile` a room policy asks — and the door names each factory by the
  type its file exports (`room.WindowFactory`, `loop.RetryFactory`, …),
  aliases that generate no Lua. `Split`, `Verdict` and a `Check` are
  `---@struct` with their optional fields marked. Two readings changed
  form for the checker and not the reader: the profile's whole numbers are
  floored where they are formatted, and `opts_of` is generic so a factory
  keeps its opts' type through the prelude. The 213 policy specs pass
  against the generated Lua, and `policy_test.tl` (`htl test`) holds
  `split`, `retry` and `escalate`'s default judgement.

- `knl_adapter` is written in Teal (`blocks/lib/knl_adapter/init.tl`,
  embedded through `include_tl!`): the two Ports are records with the
  metatable the Lua gave them — the same `__index` class, so
  `LLMPort.new{...}` and `port:open(conf)` read as they did — and the
  checker holds a provider impl to `build` / `parse` / `classify` and a
  tool source to `declare` / `invoke`. `Verdict`, `Profile`, the count
  cache and what the transport `Seen` are records beside `M`.
  `host_types.d.tl` grows the `mcp` bridge (`list_tools`, `call`), and
  `llm_proto`'s `Adapter` names `DEFAULT_MAX_TOKENS`. The 74 knl_adapter
  specs pass against the generated Lua, and `knl_adapter_test.tl` (`htl
  test`) holds the Port contracts and the tool binding.

- `session` is the second module written in Teal
  (`blocks/lib/session/init.tl`): the same `load` / `save` / `clear` over
  `std.kv`, with `Messages` (`{{string:any}}`) as what `load` answers and
  `save` takes. Its record is named `M`, so the generated module reads as a
  hand-written one does (`M.NS = ...`, `return M`) and a vendored copy is
  edited the same way. `host_types.d.tl` grows with it: `std.kv` (`get` /
  `set` / `delete`) and the `log` bridge (`debug` / `info` / `warn` /
  `error`).

### Removed

- The seal is gone. Every embedded module can be shadowed and vendored, the
  kernel and its declaration layer included: a `lib/knl/init.lua` is the kernel
  that run uses, and `agent-block vendor knl` (or `knl_adapter`, or `lshape`)
  writes the copy with the specs that check it. `AGENT_BLOCK_UNSEAL` no longer
  exists — there is nothing left for it to downgrade — and `vendor --list` no
  longer prints a `sealed` column. Every module here is Lua so that a project
  can change any of it, which is what a runtime that is Lua on top of Rust is
  for; a module being well tested and a module being replaceable are
  independent properties, and the seal took the one for the other. What is
  true, and what the seal stood in for, is that a replacement of the kernel has
  to keep what the rest of the binary reads by name — and that is said where it
  can be checked rather than asserted in prose: the module doc of
  `crates/agent-block-core/src/bridge/knl.rs` for the Rust half, and the specs
  `vendor knl` writes beside the copy for the Lua half. `knl_types` is still
  the one embedded module with no file to hand out, being generated at start
  from the Rust types; a filesystem copy of it wins over the generated one, and
  `vendor knl_types` now says that rather than calling it sealed.

### Fixed

- A `coding.run` plan check that percent-encodes one of the run's target
  paths is refused when the plan is filed, rather than run every iteration
  until the cap. A framework's dynamic-route directory — `[ns]`, `[id]`,
  `[...slug]` — reaching a check as `%5Bns%5D` names a file that does not
  exist and that no edit will bring into being, so the check cannot pass in
  this run or any other; the run then spends every remaining iteration
  re-running it. What the model got back from running it was the shell's own
  `No such file or directory`, which has been shown not to be enough to make
  it write the path differently.

  So `M.plan_of` says it at the filing, in the terms the model has to act on:
  `steps[1].check names '<what was written>', which is '<the path>'
  percent-encoded: that path does not exist, so the check can never pass. Use
  <the path> exactly as written.` The refusal is the filing's, like a
  malformed plan — the tool answers `bad_plan`, no plan is stored, the model
  refiles, and nothing counts as an edit or as progress. Every offending check
  in a plan is named in the one message, so a plan with three of them is one
  round trip. `declare` mode files no plan and is untouched.

  The test is a decode-and-compare rather than a list of characters: if a
  target path appears in a check once its escapes are resolved and did not
  appear before, the model encoded it, whatever it encoded — an encoded slash
  in a path with no brackets at all is the same mistake and is caught the same
  way. A check that merely contains a `%` decodes to itself and cannot trip
  it. `M.plan_of` takes the targets and the repository to hold a check
  against; called without them it checks what it always did.


- `coding.run` with `done = "plan"` ends the run when every check the model
  filed passes, instead of running to the iteration cap. `M.decide` required a
  declaration — an answer with no tool call — in every mode, and a model that
  keeps calling tools never produces one: a run whose plan was filed, whose
  seven checks all passed and whose verify was green burned all ten iterations
  and reported `ok = false, failure_reason = "max_iters"` with every fact
  green.

  The declaration is there because a green verify is not enough by itself — a
  spec spanning a function and the tests it asked for goes green before the
  tests exist — but plan mode already has that covered, and has it in a better
  form: the checks are the model's own description of what finished looks
  like, filed in advance, in shell commands, and confirmed by the harness
  rather than taken on the model's word. The test a green verify cannot see is
  one of the checks. So the declaration is no longer waited for in that mode;
  it still ends the run when the checks agree, being the same condition. A
  plan with no checks in it still never ends a run — zero of zero passing
  describes nothing — and `declare` mode is untouched. The seed says the new
  rule too, since a model told to announce an ending that has already happened
  keeps calling tools.


- `agent-block knl sessions` / `export` / `backup` with no `-p` read the
  project they are run in, instead of failing with `no kernel database at
  '<home>/.agent-block/projects/./knl.sqlite'`. `-p/--project` defaults to `.`,
  and the kernel database is placed under a name DERIVED from the root's text
  (`project_slug`), so `.` slugged to `.` and the reader looked somewhere
  nothing had ever written. `project_slug`'s doc states the precondition — the
  caller passes a root it resolved, because a relative path would slug two
  different projects to the same name — and the host honoured it by
  canonicalizing in `host::run`, which left every path that does not go
  through the host: all four subcommands. `-p` with an absolute path always
  worked, which is why this survived.

  The root is now resolved once, in `main.rs`, right after parsing and before
  `.env`, the sandbox and the host, so every consumer gets the same absolute
  root and the host's own canonicalize has nothing left to do. A `--project`
  that cannot be resolved is refused in those terms rather than carried into a
  path built from it: `--project '<path>' could not be resolved`, naming the
  flag the caller got wrong instead of a file they have never heard of.

- `knl <verb>` on a project whose log has never been written names the project
  it looked for, not only the file it did not find. The path is the slug of a
  root, which a reader cannot un-slug at a glance, so "nothing here yet" and
  "you are in the wrong directory" used to produce the same sentence. A
  `--store` the caller typed is still reported back as typed — it was derived
  from nothing, so there is nothing to explain.

### Docs

- The README's "Overriding a block or a module" says what a vendored copy's
  history is: git. `vendor` writes a plain file with the version in its
  header and keeps nothing else — no hash, no `--diff`, no backup on
  `--force` — because the log of the project the copy lives in answers every
  question those would (what was edited, what upstream changed, how to merge
  the two, what to send upstream).

- Doc comments in the bus, MCP handler and host modules said which internal
  note a decision came from rather than what the decision was — a reference
  no reader outside this machine can follow, and one that outlived the note
  it pointed at. Each now carries the reasoning itself: why the dispatcher
  awaits one handler at a time, why a second `bus.on` for the same kind
  replaces rather than refuses, why notifications reach Lua on the Isle that
  defined the callback, why they travel on a bounded channel. Build-order
  numbering is gone from the same comments, which describe what the code is
  rather than the order it arrived in.

- The README says what an embedded module is, under "Writing a module": one
  `lib/<name>/init.lua` that returns the table of what it exports and writes
  nothing onto globals, replaceable by a project's copy of the same name that
  can wrap the original, with its checks beside it in
  `lib/<name>/spec/*_spec.lua`, the opts its public functions take and the
  values they answer declared as `M.shapes` and asserted at the boundary in
  dev mode beside refusals that stay loud in prod, and a header in English
  that says what it is, how it is used and what it does not do. The seven
  spec files still called `*_test.lua` are `*_spec.lua` now, which is what
  every other one was already called; discovery reads the `spec/` directory
  and the file's use of the framework, never the suffix, so only the names
  changed.

## [0.39.0] - 2026-09-20

### Added

- A project's own `.agent-block/` is the first tier of both lookups:
  `<project>/.agent-block/blocks/` before `<project>/blocks/` before
  `$AGENT_BLOCK_HOME/blocks/`, and `<project>/.agent-block/lib/` before
  `<project>/lib/` before `$AGENT_BLOCK_HOME/lib/` (with `script_dir` still
  ahead of all of them and the embedded sources behind). Only directories that
  exist are searched, so a project that has never made a copy is unaffected.
  The order has a reason at each end: the dot directory is the project's own,
  versioned with it and beside its `.gitignore`, while a file under
  `~/.agent-block/` answers for every project on the machine — the shared
  fallback for what every project should have, and the wrong place to make one
  project behave. The CLI's `-b <name>`, the MCP server's registry and
  `require` all read the same roots, and the seal is checked over them.

- `agent-block vendor [--path <dir>] [--force] <name>...` and `agent-block
  vendor --list`: write an embedded module into the project, to edit as its
  own. Changing an embedded module was already possible — a file of the same
  name in a `lib/` tier wins — but getting the original out of the binary meant
  finding the crate's source tree and copying by hand, and such a copy records
  nothing about where it came from. The copy lands at
  `<dir>/.agent-block/lib/<name>/init.lua` (`<dir>` defaults to `-p/--project`),
  `agent` and `coding` with the rest because every embedded entry is reached by
  `require`, and opens with a
  header naming the version it came from, what it now answers for, and the
  `require("embedded.<name>")` that still reaches the original; nothing keeps
  the two in step afterwards, and the header says so. A module is written
  whole, sub-modules included, and a dotted name on its own is refused. A
  sealed module is refused — a copy of the kernel would only fail the next run
  — and a pack (`policy`, `supervisor`) is written with a warning, because a
  pack is a value handed to `knl.device` rather than a registry the host reads.
  An existing copy is left alone unless `--force` says otherwise. `--list`
  prints what there is: name, `sealed` / `pack`, and `vendored` when this
  project already has a copy.

- `agent-block knl export --session <ID> --as events|messages`: one session's
  log, as JSON Lines on stdout, one record per line. The reader that wants a
  run's facts most is not the process that wrote them — a job manager, a test,
  a person after the fact — and until now every way to read them was Lua
  running inside the host. `--as events` is the stored log, read through the
  kernel's own store so the upcaster chain runs and a stream written under an
  older schema version comes back in the current shape; `--as messages` folds
  it to the conversation it holds (`msg_user` / `llm_response` / `tool_call` /
  `tool_result`, one record each, carrying `beat` / `seq` / `epoch_ms` /
  `kind`), mirroring the Lua kernel's `knl.export`. `--store` reads another
  database; without it the project's own is used, resolved from `-p/--project`
  the same way `knl.open{}` resolves it. A missing session or an unreadable
  store is a one-line `error:` on stderr and exit `1`.

- `knl.export(session, { as = "events" | "messages" })`: the same two forms
  from inside a script, read through `session:events(from)` page by page
  until the log ends — never one bounded read — so the length of the log and
  the shape of the table underneath are not the caller's to know. A
  `messages` entry carries `beat`, `seq`, `epoch_ms` and `kind` beside `role`
  and `content`, an `llm_response`'s `usage` and `stop_reason` stay on it, and
  a `tool_result`'s content is never cut. This is the read a consumer should
  build on; `session:query` stays for the questions only SQL can ask.

- What the window dropped is on the record. `policy.window`'s fold answers a
  second value beside the request — `{ dropped, kept, seed_kept, before,
  after, limit }`: the beat ids it left out (oldest first), how many it kept,
  whether the seed stayed, and the token count before and after against the
  limit it fitted to (the three counts only with `fit`) — and `knl.beat`
  writes it as `llm_request.data.window`, in the same event as the request it
  describes. A fold that answers one value is unchanged. `knl.views.beats`
  gains `dropped`, `before` and `after`, NULL for a beat whose request carried
  no report, so "what did this run forget, and when" is a view rather than a
  guess from the size of the tool results.

- `job.defer(reason)` and `outcome = "deferred"`: a block that looks at what
  it needs before it starts (an endpoint, a pod) and finds it not there
  raises this, the process exits 75 (sysexits `EX_TEMPFAIL`), and the job
  manager records the run as `deferred` — neither `ok` nor `failed`, so a
  list of runs shows a pod that was down as that. The manager keeps no
  count and no backoff: the check is the block's first lines, as systemd's
  `ExecCondition=` is a unit's, and how many deferrals are too many is the
  lane's question. Observed under a manager: six identical runs two
  minutes apart, all recorded `ok` because the block reported the failure
  in its value, and nothing in the list said the endpoint was gone.
- `LLMPort:probe(conf)`: is the server behind a Port up and serving, in one
  GET and no tokens — `/health` on the compatible servers (vLLM, llama.cpp,
  TGI: 200 / 503), the models list on api.openai.com and Anthropic — read
  as `{ alive, kind = ok | unavailable | down | unreachable, status?,
  message? }`. The adapters' `health(spec)` behind it, `llm_proto.ping` and
  `llm_proto.health_of` under that.

- `policy.repeat_cap`: a wrapper over a device's `tools` that refuses the
  same call — tool and arguments — past a count when nothing has changed in
  between. A model whose window has dropped an old read asks for it again,
  and again when that drops too, and never edits; measured against a file
  larger than the window, one range was read eleven times. The count is read
  off the log through a binder (`policy.repeat_cap{ max, resets }(session)`),
  as `carry` reads its note, so a restarted process counts the same; a
  successful call of a tool in `resets` (an edit) starts every count over.
  The refusal is a return value the kernel records and the model reads.
- `coding` (`require("coding")`), an embedded consumer beside `agent`:
  `coding.run{ spec, targets, verify, repo?, llm = { port, conf }, iters?,
  turns?, timeout?, store? }` edits the target files through path-locked
  `std.fs` tools until the verify command passes, with the spec as the
  pinned seed, large files entering as a structural map of their
  declaration lines, and every part in a seam the kernel already has —
  `window{fit, keep_seed}`, `result_cap`, `repeat_cap`, `carry`,
  `stagnation`, `verdict{timeout}` — plus the grant of beats on the session.
  It answers `{ ok, iters, summary, session, baseline_ok?, failure_reason?,
  last_error? }` and holds nothing the seams do not: no retry policy, no
  branch on a model's name, no commit or branch of its own. The verify runs
  once before the first beat (`baseline = false` opts out), so the record
  has the run's starting point, `timeout` takes its first measurement from
  it, and a repository that was red before the model touched it says so in
  the seed and in every failure after — a continuation run over an earlier
  attempt's worktree is red this way as a matter of course, and a model
  that cannot tell "still failing" from "you broke it" edits the wrong
  thing. `failure_reason = "no_edits"` names three iterations with no edit
  landed, which a caller retries differently from a build that stays red. `compile_loop` sold the same
  job as a block with a loop and a fold of its own and went in 0.38.0 when
  the seams could carry every part; this is the wiring, promoted the way
  the four-layer table says a module is — proven in a lane that ran it
  unattended against a real repository, then a second consumer wanted it.
  Copy-on-write like `agent`: a project's `lib/coding/init.lua` shadows it.
- `examples/coding_loop.lua`: `coding.run` from the shell — the spec is
  `--prompt`, targets / verify / repo the environment, the provider Anthropic
  or any OpenAI-compatible server — returning one JSON string, so as a block
  with a `job.toml` beside it `agent-block serve` runs it unattended.
- A run's record carries the block's answer. `agent-block -s` gained
  `--result <FILE>` (or `result` in `--config`; no env binding, see below):
  the value the script returned, written verbatim — the CLI printed it
  nowhere, and stdout is the logs. `agent-block serve` points each run at
  `runs/<job>/<run_id>.result` under its home and
  records what came back as `run_ended.result` (whole up to 64 KiB;
  past that `result_path` and `result_truncated`), and `GET /runs`,
  `GET /runs/<id>`, `runs_list` and `run_get` answer it, decoded when it is
  JSON. The same block called through `run_block` already handed its value
  to the caller; a run is not a second contract.
- `agent-block mcp` carries the job manager's five verbs as tools —
  `jobs_list` / `runs_list` / `run_get` / `job_run` / `run_stop` — each one
  route of `agent-block serve`'s HTTP listener, sent over loopback with the
  token the manager minted (`--serve-url` names the manager; the default is
  the manager's default bind). The MCP server is a client of the manager and
  nothing more: it neither starts it nor waits on a run, and when the manager
  is not running the tool says so.
- `agent-block serve`: a thin job manager. A block that has a `job.toml`
  beside it (`every = "2m"`, `timeout = "10m"`, `prompt`, `context`) is run
  on that interval, each run in a process of its own — `agent-block -s
  <block>` in the block's project root, with its own `.env`, labelled
  `job=<name>` / `run=<run_id>` on its project's log — and the manager
  records every start and end on a session log
  of its own (`$AGENT_BLOCK_HOME/serve.sqlite`), which is the only thing it
  reads to decide: one live run per job, `every` counted from the previous
  end, a manager-wide `--max-runs`, a run that never ended closed as `lost`
  on the next start. The manager holds no state of its own; a restart
  continues the same record (each start opens a session of its own and reads
  across all of them with the kernel's `$sessions`). It answers over a
  loopback HTTP listener (`--bind`,
  default `127.0.0.1:7788`; a bearer token minted into
  `$AGENT_BLOCK_HOME/serve.token` is required on every request): `GET /jobs`,
  `GET /runs`, `GET /runs/<id>`, `POST /jobs/<name>/runs` (run now),
  `DELETE /runs/<id>` (stop). The unit a service manager holds is this one
  process; a lane adds or removes a job by adding or removing a file.
  `docs/runbooks/job-serve.md` has the systemd and launchd units.
- `job` (`require("job")`): the manager's Lua — `decl` / `read` / `tick` /
  `run` / `reconcile` / `runs` / `request` / `stop`. `tick` is a pure
  function of the declarations, the facts read off the log, and the time, so
  the decision is specified without a clock or a process; `run` is a record,
  a `sh.exec`, and a record.
- `bus.on("http", ...)` has a source: `BlockConfig::http_source` starts an
  axum listener whose every request becomes an event (`{ method, path,
  query, body }`) and whose handler's `{ status?, body? }` is the response.
  `Host` and `Origin` must name a loopback host or the bound address (a 403
  otherwise — a loopback bind alone does not stop DNS rebinding), and a
  configured bearer token is required (401). Nothing that fails those checks
  reaches Lua.
- `sh.exec` says `timed_out = true` on a result that hit its `timeout`,
  beside the `error` message it already carried, so a caller can tell a
  command that did not answer from one that could not start without reading
  prose.
- `agent-block -s --label key=value` (repeatable): every `knl` session this
  run opens is labelled with it, under the `meta` of its `session_opened`. A
  value is read as JSON when it parses as a scalar (`n=2`, `retried=true`)
  and as text otherwise — `meta`'s own vocabulary. This is what a caller
  running the same block over and over needs to tell the runs apart
  afterwards, and it replaces giving each run a database of its own: one
  project, one log, runs told apart by what they were labelled. No env
  binding, deliberately — it names one run, and an environment variable is
  inherited by every process the block starts.
- `agent-block -s --config <FILE>`: one run's own inputs as a JSON file —
  `{ prompt, context, result, labels }` — read before the environment and
  the flags, later winning. One argument instead of four for a caller that
  starts runs, and free text stops going through shell quoting on the way.
  A misspelled key is refused rather than a run that silently went without
  its prompt. `job.run` writes the file beside the run's result
  (`runs/<job>/<run_id>.config`) and `job.command` names it, so a run's
  command line is three arguments and no environment.
- `knl.open{ meta = … }`: a session opened with labels, written on its
  `session_opened` and carried through `open_child`. A script's
  own `meta` wins on a key `--label` also names. `knl.views.sessions` lists
  every session in the log with the `meta` it was opened with, as the
  column's own JSON text, so "which run was this" is
  `json_extract(meta, '$.run')` on one database rather than a path to a
  database per run.

### Changed

- The kernel's event store is eventsdb 0.5.0. Two things change for a caller.
  Opening a store file another process is holding now waits the busy timeout
  instead of failing at once, so two hosts starting on one project no longer
  race to a `busy` that arrived in under a millisecond whatever timeout was
  set. And a `session:query` that selects a cell JSON has no value for — a
  `BLOB`, an infinite `REAL`, `TEXT` that is not UTF-8 — is refused with the
  column named and the SQL that reads it (`hex(col)`, `CAST(col AS TEXT)`),
  where it used to hand back the string `"<blob>"` or nothing at all. No
  column of the log produces any of the three; a statement that builds one in
  an expression now says so instead of answering with a value that cannot be
  told from a real one.

- `policy.window`'s raise says which number it counted. When no event in the
  history carries `meta.beat` the whole of it is the seed and that is what
  does not fit; the message used to call that "the newest beat", which reads
  as a window regression. It now says the history is unmarked, what it
  counted, and the two ways to mark it.

- The beat a fact belongs to is `meta.beat`, not a key of the envelope. An
  event is `kind` / `meta` / `data` and the kernel's stamps at the top, and
  nothing else — which is what the store itself keeps — so a correlation the
  caller declares belongs with the other labels a reader groups by. Writing
  `beat` at the top level is now refused, and the refusal says where it goes.
  The stored schema version is `2` for it, and a read-time upcaster moves a
  version-1 event's top-level `beat` into its `meta`: a log written before
  this reads back in today's shape, with its bytes untouched. There is no
  `beat` column any more (see below): a query reaches the label with
  `json_extract(meta, '$.beat')`, which the log carries an index for.

- The kernel's event store is an `eventsdb` SQLite log. The kernel's own
  `EventStore` is unchanged and so is everything above it — a session is still
  a stream, an append still lands, a decision is still taken inside the write
  — and what is underneath is now a store with a migration ladder for the
  table's shape, a stored per-stream `seq` counter, a global `position`, a
  pool of read-only connections, and a transaction hatch the two-stream write
  and the close-time child scan go through. A log is opened **once per file
  per process** and the sessions in it are streams of it, which is what makes
  a session tree one transaction on one connection rather than two logs
  racing for one file.

- A `knl.sqlite` written by 0.36.0–0.38.0 is migrated on the first open,
  automatically and once. Its events are imported keeping the time and the
  schema version they were written under — so the upcaster written for them
  still applies — with the old `beat` column moved into `meta`, and every
  row's reassigned `seq` is checked to be the one it had before the
  transaction commits. Nothing is asked of the operator, and a crash part-way
  resumes on the next open.

- The published event schema (`knl.api().schema`) gains `position` and loses
  `beat`, and the key is `position` rather than `(stream, seq)` — which is
  still unique beside it. `position` is the log's global order across every
  stream of one database, so a read *across* sessions has an order to use;
  a read within one session orders by `seq`, as before. The shell's
  declaration of the same table (`knl.shapes.schema`) moves with it.

- `store = "mem"` sessions can have children and can be resumed by name. The
  ephemeral log is one database per run with one writer, so a `"mem"` session
  is a stream of it like any other. It used to be a shared-cache database per
  session, whose locks are per *table*: a child's first write met
  `SQLITE_LOCKED` while its parent held the table and no busy timeout waited
  that out, so a tree on `"mem"` was refused. There is nothing left to refuse.

- `policy.verdict{ timeout }`: which check the next window is read off is
  now the caller's choice, `timeout.measure` — `"longest"` (the default),
  `"last"`, `"last_ok"`, `"first"`, or the caller's own `fn(events, kind)
  -> seconds | nil` — and a plain number for `timeout` is handed to every
  check as it is, reading nothing. Before, the window was always read off
  the latest answered check, pass or fail. Measured against a repository
  whose verify takes about forty seconds whole, a failing check stopped
  early at a compile error, the window was read off that quick failure,
  and the whole pass that followed was cut at the floor and recorded red
  — a green run reported as a failure. Whether a failing check is quicker
  than a passing one is a fact about the repository, not a rule, so the
  reading is chosen rather than assumed; the default assumes nothing about
  direction (the longest reading never shrinks, and a check that was cut
  off counts as the seconds it was given, a bound it exceeded, so a cut-off
  widens the window instead of being forgotten). `coding{ timeout }` takes
  the same forms.

- `llm_proto.transport` retries a failure that never answered — a refused
  connect, a name that would not resolve, a deadline, a read cut — the way
  it already retried a 429 or a 5xx, and the way the official SDKs do by
  default. Before, the host's raise went straight out and a beat that hit a
  pod still coming up failed on the first refusal. The backoff is now the
  SDKs' curve (half a second doubling to a cap of eight, shortened by up to
  a quarter, deterministic in the salt) instead of one second doubling to
  thirty, and a `retry-after` past sixty seconds is no longer believed.
  The retry is still held in this one layer: `policy.retry` remains a
  predicate for a loop that wants one, and the coding block still does
  not stack one on top.

- The `serve` runbook's systemd and launchd units set `PATH`. A run inherits
  the manager's environment, and a service manager's is the system default
  without the user's toolchains: a block that runs `agent-block` or `cargo`
  found neither (exit 127), a failure a shell never shows because a shell's
  `PATH` has them. The `job` module's doc also says what `outcome` is not:
  the process's word, not a reading of the block's answer — a block that
  reports failure in its return value ends `ok`, and a block whose work could
  not be done should raise.

- The MCP guide says what this surface is for, and what it is not. A stdio
  server is a subprocess of its client, so a run still going when the client's
  session ends goes with it, and the environment is the one the client launched
  the server with rather than the caller's shell — `AGENT_BLOCK_KNL_PATH` set
  per run reaches the shell that set it and nothing else, so every run through
  this server writes to the one session log resolved at startup. Both are
  properties of the transport, not gaps to close: a stdio server outliving its
  client would be the bug. What the guide adds is the consequence — the blocks
  that belong here are the ones whose answer belongs in the conversation, long
  work gets its own process through the CLI owned by whatever schedules it, and
  a block that wants its own log takes the path as an argument and opens with
  `store = { sqlite = <path> }`. Long blocks still run; they are not refused.

### Removed

- `AGENT_BLOCK_PROMPT`, `AGENT_BLOCK_CONTEXT` and `AGENT_BLOCK_RESULT_PATH`
  are no longer read. The three name one run, and an environment variable is
  inherited: a block that started another `agent-block` handed its child its
  own prompt and its own result file to write over, and the child took them
  by just not passing the flags. They are `--prompt` / `--context` /
  `--result`, or the same keys in `--config`. What belongs to the host rather
  than to a run — where the databases live, the sandbox, `AGENT_BLOCK_HOME` —
  stays in the environment, read from the project's `.env`.
- A run under `agent-block serve` no longer gets a database of its own.
  `job.command` starts it with `--label job=<name> --label run=<run_id>` and
  names no store, so the block writes to its project's log like every other
  run of it; `AGENT_BLOCK_KNL_PATH` is gone from the command, and with it the
  `log` field on `run_started` and the `log` column on the run views. The
  per-run database answered "which run was this?" by breaking the rule above
  it — the project's log stopped being one stream to read. The label answers
  the same question inside that one log (`knl.views.sessions`, or
  `json_extract(meta, '$.run')`). The manager still keeps
  `runs/<job>/<run_id>.result`: that is the block's answer, not a log.

### Fixed

- A query whose statement does not compile is a `validation` error again, not
  a `storage` one. The store underneath has no statement class and files a
  misspelled column or a syntax error with the disk faults, so a reader that
  asked for a column the schema no longer has was told the store was unwell
  rather than that its statement was — and a fallback that branches on the
  class took the wrong branch. The query path now reads SQLite's own wording
  back (`no such column`, `no such table`, `no such function`, `syntax error`,
  `near "`, `wrong number of arguments`, `ambiguous column name`) and answers
  `validation: sql: <reason>` for those, leaving every other failure — busy,
  timeout, a real store fault — exactly where it was. A statement class in the
  store itself is asked for separately; this stands in until it lands.

- After a restart, a requested run never began. Whether a request had been
  answered was read by `seq` — a later `run_started` of the same job — and
  `seq` counts within one stream, while the manager's record spans one
  stream per start: yesterday's start carried a larger `seq` than today's
  request and was read as its answer. Every "after" and every "newest
  first" in the `job` module is now by `epoch_ms`, with `seq` breaking
  ties within a stream. The e2e now asks for a run after the restart.
- `agent-block serve`'s HTTP handler kept no session handle: it resumed the
  manager's session on every request and let the handle go, and a handle
  that goes away records `session_closed` on its stream — the kernel's rule
  for a dropped handle — after which the stream refuses to be resumed. Six
  requests in, every request answered 500. The handler now holds one handle
  for the life of its Isle. Found on the machine, not by the e2e, which ran
  out before the collector did; the e2e now makes enough requests to cross it.
- A stop request was recorded as `stopped` while the run kept running. The
  manager aborted the task awaiting `sh.exec`, and an abort does not reach a
  command that is already running (nor would dropping the future reach past
  the direct child). `sh.exec` takes `opts.label` and `sh.kill(label)` ends
  that command's whole process group — SIGTERM first, so a run that is
  itself an `agent-block` host forwards the end to the commands it started
  (a SIGKILL would have left those running under nobody), SIGKILL after
  twice the task grace. The manager labels each run with its id and stops
  it by name, and the exec's answer says `killed = true`, which is what the
  record says `stopped` from. The e2e now checks that the run's own child
  process is gone.
- A timed-out `sh.exec` takes what the command started with it. It killed the
  command and nothing below it: `kill_on_drop` reaches the direct child, and
  `sh -c "cargo test"` is one process with the test binary two below, so a
  build that hung left that binary running. On a shared machine it stays there
  — this host has been brought down once by concurrent builds, and an
  unattended loop that times out repeatedly is the same shape arriving on its
  own. Each command now runs in a process group of its own and the timeout
  kills the group. Measured both ways: with the group the descendant is gone
  after the timeout, without it the descendant is still running.

  A group of its own also takes the command out of the group the terminal
  signals, so Ctrl-C no longer reaches it directly. The host forwards it — one
  listener kills the live groups, waits `AGENT_BLOCK_TASK_GRACE_MS`, then ends
  the process. The wait is what lets a shutdown path that is already listening
  finish first, which is why `bus.serve`'s own handler still runs the show when
  it is the one serving; the exit is what keeps Ctrl-C meaning what it did for
  a plain script, since installing a listener at all takes the default
  disposition away.

  `AGENT_BLOCK_SH_PROCESS_GROUP=0` puts it back the way it was, for a caller
  who wants the command in the host's own group. `libc` moves from a
  Linux-only dependency to a Unix one, because `killpg` is POSIX and the macOS
  builds need it too.

### Docs

- What the exit code says, in the README: `0` ran and returned, `75` did not
  start (`job.defer`), `1` raised or never got to run, `2` did not parse.
  A block that reports failure in its return value exits `0`, so a caller
  testing `$?` alone will not see it, and a caller testing only for non-zero
  reads a `deferred` run as a failure. The runbook says which outcome the
  manager reads off each of them.
- How to stop a run, in the job-serve runbook and the MCP guide: `run_stop`
  (`DELETE /runs/<id>`), which kills the run's process group and records
  `stopped` — not a kill by pid, which records `failed` and loses the
  difference between a run that broke and one somebody stopped, and not a
  `pkill -f`, which misses the grandchildren and matches the shell that
  issued it. The order when the run's endpoint is going away too:
  `runs_list` → `run_stop` → read `stopped` back → take the endpoint down.
  `runs_list` and `run_stop` say the same in their tool descriptions, and
  `deferred` joins the outcome vocabulary they list.

## [0.38.0] - 2026-09-06

### Removed

- `compile_loop` and `coding_agent` are gone, and with them the last blocks
  that owned a loop. `compile_loop` sold one guarantee — keep editing until a
  runner says green, or stop at `max_iters` — and every part it needed to sell
  it is now something a caller holds directly: the iteration is `knl.beat` in a
  `while` the caller writes, the ceiling is the grant on `knl.session`, the
  history is bounded by `policy.window` / `result_cap` / `carry`, the stop is
  `policy.verdict` or `policy.stagnation`, the edit surface is
  `std.fs.tool_specs{ allowed, path_lock }` (the `search_replace` form
  included), the runner is `sh.exec`, exposing the whole thing to a parent
  model is `agent.run{ extra_tools }`, and splitting it across children is
  `supervisor`. What the block added on top of those was the wiring, and the
  wiring is what a shell is for. `examples/knl_beat.lua` is the reference now.

  Removed: `blocks/tools/` entirely (1,164 + 215 lines of Lua and a 295-line
  README), `tests/e2e_compile_loop.rs` and `tests/e2e_coding_agent.rs` with
  their five mock modules, 14 fixtures, 11 example scripts, and the two README
  sections. `require("compile_loop")` and `require("coding_agent")` now fail;
  there is no shim. Two fixtures that had used `compile_loop.make` only as a
  source of a tool def — the registry/`extra_tools` name-clash case and the
  dispatch regression — write the def out literally instead, which is what they
  were always testing.

  `agent-block-testkit` loses its only consumer with the e2e suite that used
  it. The crate is unchanged and still published; the path dev-dependency on it
  is dropped, and nothing in this workspace exercises it now.

### Changed

- `fs_edit` says which file its line numbers address, and reports every edit
  that failed rather than the first. The tool takes a batch of line ranges and
  checks all of them against one reading of the file, applying bottom-up — so
  the numbers a caller sends must be counted against the file as it is now, not
  against the file each earlier edit in the same call would leave behind. The
  description never said so. It said the batch is checked before anything is
  applied and that a rejected call changes nothing, which is true and does not
  settle the question, and a model that numbered the second edit against the
  first one's result was not contradicting anything it had been told: on one
  run three correct edits were discarded whole because the second and third
  were low by exactly the line the first one inserted. The description now
  states the basis, and says what a shared offset across several rejections
  means.

  Reporting one failure could not show that. `expect_mismatch` returned on the
  first edit that did not match, so a caller with a wrong basis saw a single
  line whose text looked unrelated — which reads as a misread line, and the
  answer to a misread line is to read the file again. The reply now keeps its
  existing fields, first failure and all, and adds `failures`: every rejected
  edit in order, with its own reason. Several off by the same amount is a
  legible shape; one is not.

- `fs_search_replace` reports every snippet that did not resolve, and says how
  many times an ambiguous one occurs. It stopped at the first, which is the
  same shortfall as above and matters more here: this is the batch that is
  supposed to be a batch — a snippet identifies itself, so several in one call
  is coherent where several line ranges are not — and it is therefore the one
  where several go wrong together. A caller working from a reading the file has
  moved past misses every snippet in the changed region at once, and the set is
  what says the region moved; one of them says only that one line is not where
  it was thought to be. `search_ambiguous` now carries `matches`, because "it
  occurs 4 times" tells a caller how much surrounding text to add and "more
  than once" does not.

- `knl.is_session(v)` is published, and the packs use it. The kernel already
  had the judgement — it asks a handle for the whole of `knl.shapes.session`,
  which is generated from the Rust side's own types, through a pcall because
  the real handle is userdata whose indexing can raise — but kept it private,
  so every consumer wrote a weaker copy: `policy.carry` asked for one method,
  `window{ fit }` and `verdict` asked for `type(session) == "table"` (and
  refused a perfectly good session in a run), `supervisor` asked only
  `table or userdata`. One answer now, and it moves with the declaration.
  `knl.shapes.session_handle` and `knl.shapes.callable` are published for the
  same reason: both packs had retyped them locally.

- The Lua stack moves to mlua 0.12: `mlua` 0.11 → 0.12, `mlua-isle` 0.4.1 →
  0.6, `mlua-batteries` 0.5.1 → 0.6, `mlua-batteries-sqlite` 0.6 → 0.7,
  `mlua-pkg` 0.7 → 0.9 (each already published against 0.12; this repository
  was the one holding the old pin). One source change was needed —
  `ChunkMode` is reached through `mlua::chunk` rather than the crate root —
  and nothing else in the bridge, the kernel or the blocks moved. Every
  suite passes unchanged.

### Added

- `policy.verdict({ run?, changed?, kind? })` is the check a loop runs after
  every beat: `run` is the caller's closure (a build, a test, anything it can
  reach — tools included), its answer is appended to the log under `"verify"`
  stamped with the beat it judges, and `{ ok, checked, changed?, result?,
  reason? }` comes back. Three things end a loop and they now sit in three
  places: the budget is the kernel's, the model's own ending is a fact about
  the last beat, and a verdict is something outside the conversation being
  true. It is not a tool because a tool the model can decline to call cannot
  carry "it compiles". `changed` withholds a green that changed nothing — the
  pass an empty diff earns on a task whose deliverable is the test itself.
  `run` is optional: without it nothing is checked and nothing ends, which is
  the honest default rather than a green nobody verified.
- `policy.result_cap({ port, conf?, share? })` wraps a device's `tools` so no
  single tool result may take more than a share of the model's window (a
  quarter by default). It is the one shape a fold cannot absorb: `window{ fit }`
  drops whole beats and must not drop the newest one, which holds the result
  the model is waiting for, so an oversized answer ends the run. The refusal
  is an answer rather than a raise — `{ ok = false, reason =
  "result_too_large", tokens, limit, error }`, the shape `std.fs`' own
  refusals use — and it names what to ask for instead. The limit is read off
  the Port, not written into the tool: 16 KB is a fifth of a 32k window and a
  rounding error in a million.
- Counting and the window are asked of the server where it has a surface for
  them, and estimated with a stated margin where it does not. llm_proto's
  adapters gain `count(spec)` and `profile(spec)`: Anthropic through
  `count_tokens` and `GET /v1/models/{model}`; the OpenAI-compatible servers
  through vLLM's `/tokenize` (the chat form, tools and template switches
  included) and `/v1/models`' `max_model_len`, llama.cpp's `/apply-template`
  + `/tokenize` and `/props`, Ollama's `/api/show` for the window; OpenAI's
  own chat completions answer nil for both. `LLMPort` consults them through
  two optional impl methods, `tokenize` and `discover`, keeps one profile per
  (base_url, model) and the counts of the last few distinct requests, and
  falls back to the estimate — now 3.2 bytes to the token, the safe side of a
  measured 11-21% shortfall at 4 — when a server has nothing to say. A
  profile from discovery carries `discovered = true`.
- The model's context window is now something the runtime knows about, in
  two places that already existed for it. `LLMPort:profile(conf)` answers
  `{ context_window, max_output }` — read off the conf the Port is opened
  with (`context_window`, and `max_tokens` for the answer's room), so a
  window is declared once beside the model's name; a provider Port may
  override it. `LLMPort:count(request, conf)` answers a request's tokens
  (a four-bytes-per-token estimate by default; a Port with a tokenizer
  overrides it). Neither touches `knl.views.usage`, which stays the
  provider's accounting of what a call cost.
- `policy.window({ fit = { port, conf? } })` sizes the window by the model:
  whole beats go, oldest first, until `port:count(request) <=
  context_window - max_output`; `tail` is a cap on top, `keep_seed` makes
  the seed the last thing standing, and a request that does not fit even
  then raises with the numbers instead of letting the server refuse it.
- `policy.tokens({ port, conf? })` is a device `cost` in tokens: with a
  grant tagged `"tokens"` (`budget = { amount = N, tag = "tokens" }`, the
  form the kernel already documents) the balance is what the session may
  still send, and a beat that would overrun it is `stopped("budget")` with
  no call made. The count is the Port's, the same one `fit` sizes by.
- `std.fs.tool_specs` / `register_tools` gain an opt-in `search_replace` op
  (`fs_search_replace`): the model names a verbatim snippet and the text that
  replaces it, and the handler finds the snippet in the file as it is now and
  carries the edit out as `fs_edit` — same line range, same `expect` read off
  the same content, same overlap and `base` checks, nothing applied that
  `fs_edit` would not apply. Two new refusals, `search_not_found` and
  `search_ambiguous`, leave the file untouched. It exists for models that
  cannot produce an exact `expect` for lines they have read and churn on
  `expect_mismatch`; on a real-repository task the line-addressed form did
  not reach green in four runs and this form did in one to three, three
  times out of three. Which form a loop offers is the caller's choice.
- `policy.window({ tail = n, keep_seed = true })` keeps every event before
  the first beat — the seed the caller opened the session with — ahead of
  the window. A windowed loop whose task is stated in its seed no longer
  forgets it once the beats outrun `tail`; the beats between the seed and the
  window are what goes. Default unchanged (`false`: the seed goes with them).
  `fit` never drops the newest beat in the process: a request without it
  answers nothing the model asked and would send it reading the same file
  again, so when that one beat does not fit, nothing does and the fold says
  so rather than quietly handing back the seed alone.

## [0.37.1] - 2026-09-05

### Fixed

- `llm_proto`: a non-200 reply's own explanation now reaches the caller.
  `transport` reported `API error 400 (invalid_request)` and dropped the
  message `classify_error` had already extracted, so a context overflow and
  a malformed body looked the same; the error string now carries the server's
  message after the kind (`API error 400 (invalid_request): maximum context
  length exceeded`). `classify_error` also reads a top-level `message` — the
  shape vLLM answers with — where OpenAI-compatible servers nest it under
  `error.message`; the fallback used to be the bare `HTTP <status>`.

## [0.37.0] - 2026-09-05

### Changed

- **`blocks/` and `lib/` are two directories with two jobs.** `blocks/` holds
  entry points — scripts run by name — and `lib/` holds modules reached with
  `require`. Each exists at two tiers, the project root and `$AGENT_BLOCK_HOME`
  (default `~/.agent-block/`), with the project winning a name clash. The two
  never cross: a file in `blocks/` cannot be `require`d, a file in `lib/` is
  never run by name. Until now one `blocks/` did both jobs and the only thing
  separating a helper from a callable block was whether it sat at the top of
  the directory.
  - `require` searches `script_dir` → `<project>/lib/` → `$AGENT_BLOCK_HOME/lib/`
    → embedded. `<project>/blocks/` and `exe_dir/blocks/` are no longer on the
    path; a project that shadows an embedded module (`lib/agent/init.lua`) or
    keeps a shared helper moves it from `blocks/` to `lib/`. The seal, the
    `embedded.<name>` alias and copy-on-write are unchanged, just under `lib/`.
  - A module that proves useful across projects moves from `<project>/lib/`
    to `~/.agent-block/lib/` unchanged, and from there upstream. This is the
    tier that used to be missing: the workaround was `--project <some other
    repo>`, which also moved `.env`, the sandbox write root and the kernel's
    database to that repo.
- **`agent-block mcp` serves the tiers by default.** `<project>/blocks/` and
  `$AGENT_BLOCK_HOME/blocks/` are served whenever they exist; `--block-dir` is
  now optional and adds directories rather than being the only source. An MCP
  client entry needs `mcp` and `--project`, no absolute block path.
- **A block may be a directory.** `<name>/init.lua` registers under `<name>`
  next to `<name>.lua`, so the shape the CLI has always run (`-s
  blocks/<name>/init.lua`) is callable from MCP without being renamed.

### Added

- `agent-block --block <name>` (`-b`) runs a registered block by name through
  the same registry the MCP server uses, so `--block summarize` here and
  `run_block` with `block = "summarize"` there run the same file. An unknown
  name lists what is registered.

## [0.36.0] - 2026-09-05

### Added

- `agent-block mcp` — serve a directory of `.lua` blocks to an MCP client over
  stdio as one `run_block` tool. The CLI could already run a block per process,
  but a Bash invocation is in no tool list, so a calling agent had no way to
  discover that a block exists. The `block` argument is an enum of the
  registered names, so the callable set is exactly the registered set. A block
  returns a JSON string and that string is the tool result; its own LLM turns
  stay out of the caller's context. Resources carry the authoring contract
  (`agent-block://guide`), the registry (`agent-block://blocks`) and each
  block's source (`agent-block://blocks/<name>`). Block directories are
  re-scanned per request, so a new block needs no restart.
- `host::run_capture` — `run` returning what the script evaluated to instead of
  discarding it. The value was already produced and dropped; a host invoking a
  block on someone else's behalf has to hand the outcome back across a
  boundary. `run` is now a wrapper over it and behaves as before.
- `llm_proto` package (`blocks/lib/llm_proto/`): provider-neutral LLM wire protocol
  layer shared by the `agent` and `compile_loop` blocks. Request building,
  `tool_choice` / `thinking` translation, and response normalization now have a
  single implementation instead of one per block.
- `tool_choice` on every provider path. It previously existed only on
  agent + Anthropic; the OpenAI path and both `compile_loop` paths silently had
  no way to express it.
- Reasoning / extended thinking as a first-class option (`thinking`), including
  the Anthropic manual (`type=enabled` + `budget_tokens`) vs adaptive
  (`type=adaptive` + `output_config.effort`) split chosen by model generation,
  `reasoning_effort` on OpenAI, and the chat-template switch on self-hosted
  servers. Reasoning in responses is normalized to a `thinking` content block
  whether it arrives as `reasoning_content`, `reasoning`, Anthropic thinking
  blocks, or raw `<think>` tags left in the text.
- Structured outputs (`response_format`), mapped to `output_config.format` plus
  the `structured-outputs-2025-11-13` beta header on Anthropic.
- Sampling and request options forwarded per provider: `top_p`, `top_k`, `stop`,
  `seed`, `n`, `logit_bias`, `logprobs`, `top_logprobs`, `frequency_penalty`,
  `presence_penalty`, `metadata`, `service_tier`, `store`, `prompt_cache_key`,
  `safety_identifier`, `verbosity`, `betas`, and `strict` on tool definitions.
- Retry for transient API failures (`max_retries`, default 2), driven by error
  classification rather than status class: rate limits, overload, and 5xx are
  retried with `retry-after` honoured, while exhausted spend / quota (HTTP 429
  with `enforced_spend_limit_reached`, `insufficient_quota`, …) is not.
- `usage.thinking_tokens` is normalized on both provider paths and recorded on
  every `llm_response`, so `knl.views.usage` totals it and `agent.run`'s
  `usage` carries it. (The budget tracker and the `ab.llm` summary dump this
  entry originally named are both gone — see Removed.)
- `embedded.<name>` — every embedded module is `require`-able a second time
  under that prefix, resolving from memory and only from memory (the alias
  resolver sits ahead of the filesystem roots, so a `blocks/embedded/`
  directory cannot stand in for it). A project block that shadows a module can
  now reach the one it replaced: `local base = require("embedded.agent")`,
  then change the one function that differs. Shadowing was previously
  all-or-nothing, because the name a replacement needed was the name it had
  taken.
- The sealed-module check, run at start over the same filesystem roots
  `require` searches. `knl`, `knl_adapter`, `knl_types` and the vendored
  `lshape` (sub-modules included) are not a project's to replace: the kernel is
  one thing across Rust and Lua, and the declaration tests that hold the two
  halves together pass just as happily against a Lua-side substitute that means
  something else. `AGENT_BLOCK_UNSEAL=1` downgrades the refusal to a warning,
  for work on the kernel itself.
- **The kernel (`knl`).** A session log that is the only source of truth, a
  budget that is a quota rather than a tally of what was used, and one beat —
  a model call plus the tools that call asks for — over both. It is written in
  two halves: the Rust core with its syscall bridge, and the Lua kernel library
  that drives them. A project cannot replace either (the sealed-module check
  above; in Changed, the run that now fails).
  - `knl.open{ owner?, budget?, store?, parent? }` opens a session and
    `knl.resume{ session, store?, budget? }` reopens one and re-folds it.
    `knl.session(opts, fn)` is the canonical bracket — the kernel opens, runs
    the body and closes, so an error escaping the body still records the
    boundary — and it resumes instead of opening when the opts name a session.
    `local s <close> = knl.open{...}` is the alternative, and a handle nobody
    closed is closed by a drop backstop. A session is disposable: a stream whose
    `session_closed` is already in the log is not resumed.
  - The session answers `id` / `scope_id` / `owner` / `append` / `events(from)`
    / `len` / `view("tail", { n })` / `query` / `reserve` / `spend` /
    `remaining` / `exhausted` / `close`. `events` and `query` are bounded and
    answer `rows, truncated`, so a page can be told from a complete answer and
    the rest is read by paging on `from`.
  - `query(sql, params?, opts?)` reads the log with one read-only `SELECT` /
    `WITH` over the event table whose columns `knl.api().schema` publishes.
    Values are bound, never pasted; `$stream` binds to this session and
    `$sessions` to `opts.sessions`, so reading across a tree is one statement.
    `knl.views.beats` / `tool_pairs` / `ledger` / `usage` / `tree` are five
    views written that way, and a consumer's own view is a function of exactly
    the same form.
  - `reserve(n)` is the deduction that asks — it refuses without deducting when
    the balance is short — and `spend(n)` the one that does not. Neither holds
    anything for the other, so a beat that calls both is charged twice. Every
    move is an event and the balance is a fold over them, which is why two
    handles on one stream cannot hold two different answers.
  - Six kinds are the kernel's alone to write — `session_opened`,
    `session_closed`, `budget_granted`, `budget_reserved`, `budget_refused`,
    `budget_spent` — so a lifecycle or a ledger entry cannot be forged by
    appending one.
  - `knl.open{ parent = s, budget = { from_parent = n } }` opens a child on the
    parent's database: the child's opening names its parent and the allocation
    is one transaction on the parent's ledger, or a refusal and no child at all.
    Nothing comes back when the child closes, and a close is never refused for
    children still running — it records them
    (`session_closed.data.open_children`).
  - A stored event is `{ kind, beat?, meta?, data? }` and nothing else at the
    top level: `meta` is shallow (string, number or boolean) so it can be
    grouped and filtered on without knowing the kind, and structured JSON is
    confined to `data`, whose shape belongs to whoever writes the kind. `beat`
    is an id the caller mints with `knl.new_beat_id()` and stamps on the events
    that belong together; the kernel stores it and never numbers one.
  - `knl.beat(session, device)` runs one beat against a device built by
    `knl.device{ llm, tools?, tool_policy?, fold?, filters?, system?, cost? }`
    (frozen at construction; `device:with{ llm = other }` derives another) and
    answers an `Outcome` — `ok`, `refused`, `error` or `stopped`, the last being
    the planned stop when the quota would not cover the call, with nothing
    recorded and no call made. `Outcome.match` requires all four arms. There is
    no loop in the kernel: a caller composes beats on the spot.
  - A kernel failure is raised as `knl: <method>: <kind>: <reason>` and read
    back with `knl.error(e)` as `{ kind, method, retryable, message }`. The
    classes are `busy`, `storage`, `corruption`, `closed`, `validation`,
    `unsupported`, `timeout` and `refused`, and `retryable` is true for `busy`
    alone.
  - `knl.api()` publishes the declared surface, the error classes and the
    columns a query may name. The Lua shapes of that surface are `knl_types`,
    generated at host start from the Rust argument and return types, so the
    interface is declared once instead of twice; `knl.shapes` declares this
    layer's own contracts and, in dev mode, gates every declared export against
    its entry. Both readers are on the Lua module as well — `require("knl")`
    answers `error` and `api` too, so a script that took the module under that
    name is not left reaching past it for the global.
  - Full doc: the module headers of `crates/agent-block-core/src/knl/mod.rs`
    (the design), `crates/agent-block-core/src/bridge/knl.rs` (the Lua surface)
    and `blocks/lib/knl/init.lua` (the beat, Outcome, the views).
    `crates/agent-block/examples/knl_beat.lua` is the place to start — a real
    run against the API in three sections: the plain kernel, the same run with
    `policy`, and the same again with `supervisor`.
- **Kernel adapter (`knl_adapter`).** The Ports a device is built from: what
  turns a provider, or a source of tools, into the two values `knl.beat` reads.
  - `adapter.anthropic:open(conf)` and `adapter.openai:open(conf)` answer the
    `llm` closure a device takes. `conf` is `llm_proto` vocabulary (`model`,
    `api_key`, `max_tokens`, `thinking`, `tool_choice`, …) and is forwarded
    verbatim; the wire format, request building, parsing and retry are
    `llm_proto`'s and are not reimplemented here.
  - A call that did not come off answers `nil, { kind, retryable, retry_after?,
    message, status? }`, with `kind` one of `knl.shapes.call_error_kinds` — the
    classification `policy.retry` decides on. A provider's private vocabulary
    (how it says it refused, what its statuses mean) stays inside that
    provider's Port.
  - `adapter.tool(port)` and `adapter.tools(list)` build the tools map a device
    takes, keyed by the declared name with a collision a loud error, from flat
    specs or from `ToolPort`s (`declare()` / `invoke(args)`).
    `adapter.mcp_tools(server, opts?)` binds a connected MCP server's tools
    under the same `<server>__<tool>` namespace the agent block uses.
  - Full doc: `blocks/lib/knl_adapter/init.lua`.
- **Policy pack (`policy`).** Five values that plug into a device seam or into
  the caller's loop. Each is opt-in one at a time, none holds state, and the
  ones that need history read the log — so two drivers reach the same verdict
  and a resumed session is judged on its whole run.
  - `policy.window{ tail }` — a `fold` over the last `tail` beats, which then
    calls the kernel's own fold rather than assembling a second one.
  - `policy.carry{ max_bytes?, failed? }` — a binder (`policy.carry{...}(session)`)
    answering a `filter` that puts one bounded note about the beat that failed
    in front of the next request. `failed` is the caller's predicate over a tool
    pair, for tools that report a failure by returning one rather than raising.
  - `policy.stagnation{ same?, no_progress?, signature? }` — the predicate a
    loop asks between beats, answering `nil`, `"repeated"` or `"no_progress"`.
    What to do about it stays in the loop.
  - `policy.retry{ kinds?, max? }` — `fn(outcome, attempt) -> boolean,
    retry_after?`, over an `error` Outcome only, deciding on `detail.retryable`
    or on the kinds named and never on an HTTP status.
  - `policy.escalate{ strong, when? }` — `fn(outcome, device) -> device`: the
    device that came in, or one derived with the stronger llm. It changes the
    tool, it does not hand the work to anyone.
  - Full doc: `blocks/lib/policy/init.lua`.
- **Supervisor pack (`supervisor`).** The shell layer that runs the session
  structure the kernel only records. It holds no state and no loop.
  - `supervisor.child(parent, { budget = { amount, tag? } }, fn)` opens a child
    inside the kernel's own bracket, so a child closes before its parent. A
    parent balance that would not cover the allocation is `nil, err` with
    `err.kind == "refused"`; a body that raised is re-raised.
  - `supervisor.parallel(parent, children, opts?)` runs siblings at once in one
    `std.task` scope — `joiner = "isolate" | "cancel_on_error"`, `timeout_ms?` —
    and answers one result slot per entry, aligned by index.
  - `supervisor.merge(parent, sessions, opts?)` is a `fold` that reads several
    sessions into one request, in the order they were given.
  - Full doc: `blocks/lib/supervisor/init.lua`.
- **Kernel storage: a real session is a file.** A session opened without a
  `store` writes to the database the host owns, one per project —
  `{base_dir}/projects/<slug>/knl.sqlite` — so every session a project's scripts
  open is a stream in that one file, a tree opened from a default parent is a
  tree in one database, and `knl.resume{ session = id }` reopens a stream by id
  alone.
  - `AGENT_BLOCK_KNL_PATH` replaces that path whole.
  - `store = "mem"` has to be asked for by name and is for tests and mocks: one
    session, one process, nothing shared. It is not a lighter version of the
    default — shared-cache locking is per table there, so a second writer meets
    `SQLITE_LOCKED` at once and opening a child on a `mem` parent is refused
    rather than made to wait. `store = { sqlite = "<path>" }` is a file the
    caller picked.
  - Full doc: the ENV table in `crates/agent-block-core/src/bridge/config.rs`
    and the *Storage backend* section of
    `crates/agent-block-core/src/bridge/knl.rs`.
- **The async rule: the VM thread never waits on the OS.** The Lua VM's thread
  is the only worker of its own runtime — it drives every coroutine that VM
  owns, their timers and their cancellation — so anything that parked it stopped
  all of them.
  - Kernel syscalls yield: `knl.open` / `knl.resume` and every session method
    that touches the log are async, so `s:append(...)` suspends the coroutine
    instead of the VM. Nothing about the Lua changes — `pcall`, a `<close>`
    scope ending and a `for` over beats all yield in Lua 5.4. `id` / `scope_id`
    / `owner`, `knl.new_beat_id`, `knl.error` and `knl.api` answer out of the
    value and stay synchronous.
  - `std.ts` sits on its own connection thread, like the kernel's store, and
    `std.sql` / `std.kv` run each statement on the blocking pool with the lock
    taken there. Either way the statement leaves the VM thread.
  - A host task reaching user Lua — a bus or mesh handler, an injected host
    tool, `tool.call` — goes through a coroutine rather than a synchronous call,
    so a handler may await `std.task.sleep`, `std.sql`, `std.ts` or a session
    method and suspend only itself.
  - The batteries' blocking entries (`std.time.sleep`, `std.proc.pipeline`,
    `std.http.*`, `std.fs.*`) are replaced at start with async ones; Lua-side
    names, arguments, returns and error messages are unchanged. The one thing
    that does not work is handing a function that calls one of them to
    `std.time.measure`, which calls its argument synchronously.
  - With the per-call JSONL dump gone (see Removed), nothing on the VM thread
    does synchronous file I/O.

### Fixed

- `temperature`, `api_key`, and `api_key_env` were silently dropped on the
  `agent` Anthropic path — the key was read straight from `ANTHROPIC_API_KEY`,
  so callers using any other env name always failed.
- `stop_reason = "pause_turn"` ended the loop mid-answer. It means the server
  paused its own tool loop (web search, code execution, MCP connector) and the
  turn is unfinished, so the run now continues.
- A refusal (`stop_reason = "refusal"` on Anthropic, `message.refusal` on
  OpenAI) arrives as HTTP 200 and read as an empty success; it is now reported.
- OpenAI reasoning models (o-series, gpt-5) received `max_tokens`, which they
  reject; they now receive `max_completion_tokens`. Models predating the rename
  keep `max_tokens`.
- gpt-5.6 and later reject function tools while reasoning is active on Chat
  Completions; `reasoning_effort: "none"` is now set when tools are present.
- Prompt cache counters were hard-coded to zero on the OpenAI path, hiding the
  effect of caching entirely. `usage.prompt_tokens_details.cached_tokens` is now
  mapped onto the same fields the Anthropic path uses.
- Thinking control had no effect against Ollama, whose OpenAI-compatible
  endpoint drops `chat_template_kwargs`. The dialect axis is now
  `openai` / `vllm` / `llamacpp` / `ollama` and each gets a control it honours.
- Synthesized `tool_call` ids are 9 alphanumerics; Mistral's chat template
  rejects any other shape when the id returns on a tool result.
- `parallel_tool_calls` is sent for `true` as well as `false` — llama.cpp keeps
  parallel calls off unless the request asks for them.
- Gemma chat templates have no `tool` role and require strictly alternating
  turns; the transcript is flattened accordingly for those models.
- `compile_loop` could not reach `tool_choice`, `thinking`, `dialect`,
  `cache_control`, `extra_body`, or the sampling options. `conf.llm` now goes to
  the provider Port verbatim, so it is no narrower than the protocol layer.

### Changed

- A project `blocks/knl/` (or `knl_adapter` / `knl_types` / `lshape` and its
  sub-modules) now fails the run, naming the module and the file, instead of
  silently becoming the kernel the rest of the process is declared against.
  Consumers, shell packs and utilities are unaffected — shadowing those is
  still how you change them.
- **`compile_loop` runs on the kernel.** One iteration is now one `knl.beat` —
  one model call plus the tools that call asked for — inside a `knl.session`
  whose grant is `max_iters`, so the iteration ceiling is the budget and the
  beat past it stops with nothing called. The block's one guarantee is
  unchanged and is now the whole of what it adds: the verify is not a tool.
  `conf.runner` runs after every beat, whatever the model asked for and
  whatever it answered, its result is recorded as a `verify` event stamped with
  the beat it judges, and its failure goes back as the next user turn. There is
  no "DONE" turn any more, which is why a scenario that used to take two calls
  per iteration now takes one. Giving up is two readings of the log:
  `policy.stagnation` over the verify's stderr (`"stagnation"`) and a count of
  consecutive iterations that landed no edit (`"no_edits_applied"`).
  `make(conf)` keeps its contract — the same `tool_def`, the same handler input,
  the same closed JSON result — and `coding_agent` is unchanged.
- `compile_loop`'s diff mode declares `std.fs`' own path-locked `fs_read` and
  `fs_edit` (it used to wrap its own reader around them) plus `read_file_range`.
  A whole-file read over the size threshold is refused with the file's length
  and a pointer at the range read.
- `compile_loop.make` no longer registers the tool it builds. The def is
  returned and putting it in the global registry is the caller's — two runs in
  one process used to collide on a name neither of them chose.
  `coding_agent.register_tool`, whose job is registration, does it there.
- `compile_loop`'s `edit_mode = "diff"` with a missing or empty target file is
  an error instead of a silent fallback to `"full"`. A caller asking for
  minimal edits could get its file rewritten instead.
- `compile_loop` no longer inherits a provider, model or key from the calling
  agent: `conf.llm` is forwarded to the provider Port verbatim and then the
  environment answers, so nothing is injected behind a caller's back. An unset
  `provider` is `"anthropic"` (it was `"openai"` in full mode) and is resolved
  at `make()` time, so an unknown one fails there.
- `require` resolution moved to `mlua-pkg` (`Registry` + `FsResolver` +
  `MemoryResolver`), replacing the hand-rolled `package.searchers` hook. The
  priority chain is unchanged: script dir, then `project_root/blocks`, then
  `exe_dir/blocks`, then the embedded sources.
- `agent.run`'s seed event carries the correlation ids. `AGENT_BLOCK_TRACE_ID`,
  `AGENT_BLOCK_RUN_ID`, `AGENT_BLOCK_AGENT_ID` and `AGENT_BLOCK_AGENT_NAME` —
  the four the HTTP bridge already stamps on its `ab.obs` lines — are read off
  the environment and become `meta` labels on the `msg_user` the run seeds,
  beside `label = "prompt"`. Only the ones that are set: an unset variable is
  an absent label rather than an empty string, so
  `json_extract(meta, '$.run_id')` answers NULL for a run that had none instead
  of matching every other run that had none. `agent_id` is the one that can be
  absent while the obs lines still carry it — the per-process id they fall back
  to has no Lua reader. A run's events are now selected by the same id its
  model calls are grepped by.
- `-s / --script` is no longer required by clap, because a subcommand can now
  stand in for it; omitting both is still an error, raised by the CLI with a
  message naming both ways forward. `-p / --project` and `--mcp-timeout-secs`
  became global arguments, so they may be written on either side of a
  subcommand. `agent-block -s <script> …` is unchanged.

### Removed

- **`blocks/lib/tool_loop`.** It was the ReAct mechanics of one turn — call,
  dispatch the tools that call asked for, repeat — and both of its consumers
  (`agent`, then `compile_loop`) now compose `knl.beat` on the spot instead. A
  loop is written where it is run rather than provided: the kernel's header says
  so, and the two loops that replaced it are 40 lines each against its 452.
- **`AGENT_BLOCK_LLM_DUMP`** and the `ab.obs` iteration trail it gated, along
  with `AGENT_BLOCK_LLM_DUMP_ALLOW_PROD`, the `RUST_LOG`-implies-`meta` rule and
  the request/response header redaction that went with them. Every model call is
  already a durable fact in the session log (`llm_request` / `llm_response` /
  `llm_call_failed`), every tool call is a recorded pair, and each iteration's
  verify is a `verify` event — a second, lossier copy on stdout was a
  transcription of the record rather than a reading of it. Nothing records a
  header any more, so there is nothing left to redact.
- **`compile_loop`'s read-and-distill subsystem**: the size-branched digest, the
  chunker, the per-chunk summarising LLM sub-run, the byte-budget packing, the
  line index and the mtime+TTL digest cache. A file over the threshold answers
  with its length and a pointer at `read_file_range` instead. What went with it:
  `conf.target_func`, `conf.distill_threshold`, `conf.distill_chunk_lines` and
  `conf.distill_max_tokens`.
- `COMPILE_LOOP_LLM_TEMPERATURE` and the `0.0` default it backed. Temperature is
  a conf key like every other one the provider takes.
- `agent._llm_ctx_top` / `agent._log_meta` and `agent.shapes.log_meta`, the
  shims `compile_loop` reached for while it still ran its own loop and resolved
  its own correlation ids. Under the kernel a run is named by its session id and
  a call by its beat id.
- **`agent.run`'s `log_meta` option.** It was accepted and never read — a table
  a caller filled in and nothing consumed, which is worse than no option at
  all. The ids it carried reach the log from the environment instead (see
  Changed).
- `on_turn`'s `info.context_management`. The payload the loop fires carries
  four keys — `turn_number`, `content`, `tool_calls`, `usage` — and the raw
  `response.context_management` Anthropic sends is no longer among them. The
  response it rode on is recorded whole as `llm_response` in the session log,
  which is where a caller that needs it reads it. The `context_management` /
  `context_management_config` REQUEST options are unaffected.
- `agent._test_helpers()`'s `build_tools` / `registry_candidates` /
  `extra_candidates` / `resolve_mcp_group`. The same four functions were
  reachable as `agent._build_tools` and friends, which is what every fixture
  used; two accessors for one set of internals meant a spec could be written
  against the surface nobody else was watching. The `agent._*` names are the
  surviving surface. `_test_helpers()` keeps the helpers that have no other name:
  `tool_use_blocks`, `text_of`, and the three `llm_proto` OpenAI re-exports.
- `coding_agent.run`'s `name = "compile_loop"` on the conf it built. The def it
  makes is called, never registered, so the name never reached anything.
- `AGENT_BLOCK_LLM_DUMP_DIR` and the per-call JSONL dump it wrote at the HTTP
  primitive, along with the `dump = "full"` request flag that opted into it.
  The kernel's session log already records every model call — `llm_request`,
  `llm_response` and `llm_call_failed`, read with `session:query` or
  `knl.views` — so the file-based copy carried the same records a second time,
  and writing it was the last place where the VM thread did synchronous file
  I/O. The `ab.obs` `http_request` / `http_response` log events are unchanged.

## [0.35.1] - 2026-08-31

### Changed

- Updated the locked `chacha20` transitive dependency from 0.10.0 (yanked on
  crates.io) to 0.10.2, so `cargo install --locked` no longer resolves a
  yanked version. Lockfile-only change; no code changes.

## [0.35.0] - 2026-08-31

### Added

- **JSONL dump sink at the HTTP primitive (`AGENT_BLOCK_LLM_DUMP_DIR`).** When
  the env var is set, requests flagged `dump = "full"` by blocks append
  byte-exact request/response records to `<dir>/<utc>-<id>-p<pid>.jsonl`
  (one file per process) — a CI audit trail that needs no stdout parsing.
  URLs are sanitized, credential-bearing headers are redacted (exact names
  plus the obs substring policy), and headers are recorded as an
  order-preserving array so repeated names like `Set-Cookie` survive. Sink
  failures never fail the request; SSE bodies are recorded as
  `body_skipped: "sse_stream"`.
- **`mcp.connect` gained `opts.env`** — explicit env injection for spawned MCP
  servers, and the only way to hand a stripped credential variable to a
  server that legitimately needs it. Non-string values raise an error
  instead of being dropped.

### Changed

- **`AGENT_BLOCK_LLM_DUMP=full` now actually emits bodies in `compile_loop`.**
  It was previously identical to `meta`: the full-mode emit branches were
  lost when the observability layer was mirrored from the agent block. Full
  mode now emits request/response headers + body events, with credential
  headers redacted; `off` / `meta` output is unchanged.
- **Host-owned credential env vars are stripped from every child process.**
  `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` and `AGENT_BLOCK_MESH_SECRET_KEY`
  are removed from `sh.exec` children and `mcp.connect` server
  subprocesses, so code the agent runs cannot read the host's own keys.
  Custom `api_key_env` names are not covered yet (planned exec-tool
  redesign).
- **`coding_agent` builtin runners spawn via `sh.exec`** instead of
  `io.popen`, so the credential strip applies to the de-facto main runner
  path. stderr is now a real channel (reaching `compile_loop`'s stagnation
  check), and runners execute with cwd = project root (previously the host
  process cwd; override via `opts.cwd`).

### Fixed

- **`sh.exec` timeout now SIGKILLs the child** (spawned with
  `kill_on_drop`); a timed-out command no longer lingers as an orphan
  holding locks.
- Dump-sink response records are no longer lost when a response body read
  fails or exceeds the size cap — a record with `body_skipped:
  "read_error"` / `"max_body_size"` is written instead.

## [0.34.1] - 2026-08-30

### Added

- **Prebuilt binary distribution via cargo-dist.** Tagged releases now build
  `agent-block` binaries for 4 platforms (linux x86_64, macOS x86_64/aarch64,
  windows x86_64) and publish them to GitHub Releases together with shell /
  PowerShell installers — aimed at CI usage, where
  `curl -LsSf .../agent-block-installer.sh | sh` replaces a cargo build.
  Homebrew tap publishing is intentionally left unconfigured for now.

## [0.34.0] - 2026-08-30

### Added

- **First-class tool-calling in `compile_loop` (#1).** The multi-file loop
  now accepts edits from either channel: SEARCH/REPLACE text blocks
  (unchanged) or the new `apply_search_replace {path, search, replace}`
  write-side tool, which applies one edit through the same allowlist and
  two-stage matcher and writes to disk immediately. An iteration that
  applied at least one tool-channel edit proceeds to verify even when the
  final response carries no SR text. Agentic-tuned models that treat
  declared tools as the primary way to act can now complete the whole loop
  via tool calls instead of dead-ending in a read-only tool loop.
- **`tool_mode` conf for `compile_loop`** — `"auto"` (default: read tools +
  `apply_search_replace`), `"read_only"` (previous behaviour), `"none"`
  (no tools declared; for callers that inline all file contents in the
  spec), and `"adaptive"` (starts as `"auto"`, then drops all tool
  declarations and embeds the current file contents when the declared
  tools stall the loop — two consecutive zero-edit iterations or a
  tool-call-cap blowout).
- **`extra_tools` conf for `compile_loop`** — callers can inject
  additional tools as `{name, schema, handler}` (the agent-layer nested
  form); they are declared alongside the built-ins and dispatched inside
  the tool loop, with handler errors propagated as recoverable
  tool_result text.
- **New `agent-block-testkit` crate** — in-process mock LLM servers
  (`server::MockLlm`, Anthropic Messages / OpenAI Chat Completions) and a
  provider wire-shape catalog (`shapes::*`) covering both spec-conformant
  and deliberately broken tool-calling shapes observed on
  OpenAI-compatible stacks in the wild. The compile_loop e2e suite is the
  first consumer.

### Changed

- `compile_loop`'s OpenAI response normalizer tolerates non-conformant
  `tool_calls` shapes: `function.arguments` arriving as a JSON object
  (Ollama native leak-through, Gemini `functionCall.args`, some vLLM
  tool-call parsers) and missing/empty `id` fields (a deterministic
  `call_synth_<index>` id is synthesized and carried through the
  `role="tool"` pairing).
- `compile_loop` SEARCH/REPLACE parsing tolerates the no-space marker
  variants (`<<<<<<<SEARCH` / `>>>>>>>REPLACE`), and parse-failure
  feedback restates the exact marker literals so a model that drifted on
  marker format can recover. `MAX_TOOL_CALLS_PER_ITER` raised 8 → 16.
- `compile_loop` failure returns on the tool-loop and LLM-call paths now
  carry `modified_files`, so callers can inspect files already mutated on
  disk by tool-channel edits.

## [0.33.0] - 2026-08-25

### Added

- **Sandbox mode (`--sandbox` / `AGENT_BLOCK_SANDBOX`, Linux only).** An
  opt-in, process-wide execution boundary built from Landlock (filesystem
  and TCP) plus a seccomp filter that denies the three io_uring entry
  points with `EPERM`. Reads and executes stay unrestricted; writes are
  confined to the project root, `AGENT_BLOCK_HOME`, `/tmp`, a few `/dev`
  nodes, and the `:`-separated `AGENT_BLOCK_SANDBOX_FS_RW` list (missing
  entries are skipped). `AGENT_BLOCK_SANDBOX_TCP=0` additionally denies
  TCP bind/connect. Because Landlock rulesets and seccomp filters are
  inherited across `fork`/`execve`, `sh.exec` payloads and `mcp.connect`
  servers land inside the same boundary without any per-bridge wiring, and
  the Lua `os.*` / `io.*` stdlib is caught at the OS layer rather than
  being removed. Startup is fail-closed: if the sandbox is requested but
  the kernel enforces nothing — or the project root cannot be resolved, or
  an explicit TCP denial cannot be enforced (kernel older than 6.7) — the
  process exits with an error; a partial enforcement of the default rights
  on an older Landlock ABI warns and continues. Known limitations: Linux
  only, UDP/DNS are not restricted, io_uring is unavailable inside the
  sandbox (and its deny is compiled only on x86_64/aarch64), and TCP is a
  single on/off switch. New public module `agent_block_core::sandbox`
  (`SandboxConfig` / `apply`).

### Changed

- The `agent-block` binary no longer uses `#[tokio::main]`. Startup is a
  synchronous `parse → .env → sandbox → build runtime → run` sequence,
  because Landlock's `restrict_self` and the seccomp filter only cover the
  calling thread and threads created afterwards — the boundary has to be
  installed before the runtime spawns workers. Behaviour is otherwise
  unchanged (same multi-threaded runtime with all drivers enabled). The
  CLI also loads `{project}/.env` before reading the sandbox knobs; the
  host-side load stays in place and `dotenvy` never overrides variables
  that are already set.

## [0.32.0] - 2026-08-24

### Added

- **HTTPS (TLS) support for `mcp.connect_http`.** The Streamable HTTP
  client transport was previously built without a TLS backend, so
  `https://` MCP endpoints failed at connect with
  `ConnectError("invalid URL, scheme is not http")`. The `mcp-http`
  feature now enables rmcp's `reqwest-tls-no-provider` (rustls +
  `rustls-platform-verifier`, i.e. the OS trust store), and
  `connect_http` installs the rustls ring `CryptoProvider` idempotently
  so SDK embedders that never pass through the CLI startup path get a
  working TLS client instead of a panic at `reqwest::Client` build.
  Certificate validation follows the OS trust store; self-signed
  endpoints are not accepted (no insecure override is exposed).

### Changed

- **rmcp 1.4.0 → 3.x** (resolves 3.1.4), tracking MCP spec revision
  2026-07-28 (stateless Streamable HTTP). Wire-facing fallout absorbed
  inside `agent-block-mcp`: elicitation types renamed
  (`CreateElicitation*` → `Elicit*`), non-exhaustive wire types are
  built via constructors with wildcard match arms added,
  `Content` → `ContentBlock` (`Raw*` wrappers removed),
  `PromptMessageRole` → `Role`, and `with_stateful_mode` is replaced by
  the `legacy_session_mode` default. Sampling / roots / logging stay on
  the SEP-2577 deprecation window behind scoped `#[allow(deprecated)]`;
  the legacy initialize lifecycle remains the default.
- **MSRV 1.70 → 1.88** (required by rmcp 3.x).

## [0.31.0] - 2026-07-22

### Added

- **Cargo features on `agent-block-core`: `mesh` / `sqlite` / `mcp-http`**
  (all on by default). SDK embedders can now build a slimmer core with
  `default-features = false` and opt back into only the axes they need.
  `mesh` gates the `mesh.*` bridge and mesh relay/identity (drops the
  `agent-mesh-core` / `agent-mesh-sdk` dependencies); `sqlite` gates the
  `sql.*` / `kv.*` / `ts.*` bridges (drops the bundled `rusqlite` C build
  and `mlua-batteries` sql/kv batteries); `mcp-http` gates
  `mcp.connect_http` (drops rmcp's HTTP/SSE client transports, keeping the
  always-on stdio transport). The default feature set reproduces the
  previous behavior exactly, so existing embedders and the `agent-block`
  CLI are unaffected. A matching `mcp-http` feature was added to
  `agent-block-mcp` (default on) to gate the rmcp HTTP transport surface.
- `BlockConfig::builder(script, project_root)` + `BlockConfigBuilder` —
  a chainable builder is now the recommended construction path for SDK
  embedders. The two semantically required inputs (`script` and
  `project_root`) are passed up front; every other field starts at its
  documented default and is set via fluent setters (`.prompt(..)`,
  `.host_handler(..)`, `.auto_serve_bus(true)`, etc.), finishing with
  `.build()`. New config fields can now be added without breaking
  existing call sites.

### Changed

- **Breaking:** `BlockConfig` is now `#[non_exhaustive]`. Crates outside
  `agent-block-core` can no longer construct it with a
  `BlockConfig { .. }` struct literal — use `BlockConfig::builder(..)`
  instead. All fields remain `pub` for reading. This removes the churn
  where every field addition (recently `host_tools`, `http_client`,
  `sql_path` / `kv_path` / `ts_path`, `extra_globals`) forced every
  embedder to update their literal.
- The `agent-block` CLI now prints a human-readable error summary on
  failure (`error: <message>` followed by one `caused by: <cause>` line
  per link in the chain) instead of anyhow's default `{:?}` Debug dump.
  The non-zero exit code on failure is unchanged.
- Narrowed the workspace `tokio` dependency from `features = ["full"]` to
  the subset actually used by the shipped crates
  (`macros`, `rt-multi-thread`, `sync`, `time`, `process`, `signal`),
  trimming unused compile surface. Test builds are unaffected — each
  crate's dev-dependencies still enable the full feature set.

### Deprecated

### Removed

### Fixed

### Security

## [0.30.0] - 2026-06-30

### Added

- `BlockConfig.http_client: Option<reqwest::Client>` — SDK consumers
  can now plug in a pre-built `reqwest::Client` for the `http.*` Lua
  bridge. Use to wire in custom TLS roots, proxy, default headers,
  connection-pool tuning, etc. Defaults to a fresh
  `reqwest::Client::default()` (legacy behavior).
- `BlockConfig.sql_path` / `kv_path` / `ts_path: Option<PathBuf>` —
  per-config overrides for the three SQLite database paths used by
  `std.sql` / `std.kv` / `std.ts`. `None` falls back to the
  existing env-driven resolution (`AGENT_BLOCK_SQL_PATH`,
  `AGENT_BLOCK_KV_PATH`, `AGENT_BLOCK_TS_PATH`, then
  `{base_dir}/{name}.sqlite`). Pass `Some(":memory:")` for
  test-isolated in-memory databases.
- `BlockConfig.extra_globals: HashMap<String, serde_json::Value>` —
  inject arbitrary Lua globals (in addition to `_PROMPT` /
  `_CONTEXT` / `_SCRIPT_NAME`) into both the main Isle and the
  handler Isle before the user script runs. Use to parameterize an
  inline script from Rust without baking values into the Lua source
  (`_USER_ID`, `_TENANT`, `_FEATURE_FLAGS`, etc.). Keys collide with
  the reserved names silently, so callers are responsible for not
  stomping on the built-in globals.

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [0.29.0] - 2026-06-29

### Added

- `BlockConfig.host_tools: Vec<HostToolSpec>` — SDK consumers can now
  inject Rust-implemented tools into the Lua tool registry without
  writing any Lua. Each entry carries an Anthropic-shaped tool spec
  (`name` / `description` / `input_schema` / optional `group`) plus
  an `Arc<dyn ToolHandler>` for the async Rust callback. After
  injection the tool is indistinguishable from a Lua-defined one:
  `tool.call("...", input)`, `tool.list()`, `tool.schema()`, and
  `agent.run`'s LLM function-calling all see it uniformly.
- `inspect_tools(&BlockConfig) -> Vec<ToolMeta>` — static
  introspection of the tools a config will expose to the LLM, merging
  `host_tools` and embedded StdPkg blocks (`agent`, `session`,
  `compile_loop`). MCP server tools are deliberately omitted because
  they are only known after the MCP `initialize` handshake; use
  `tool.schema()` from inside the running script for that view.
- `ToolHandler` trait + `HostToolSpec` / `ToolMeta` / `ToolSource`
  types exposed from `agent_block_core::host`.

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [0.28.1] - 2026-06-29

### Added

- `mcp.connect` (Lua) now accepts an optional `opts.cwd` string and the
  underlying `McpManager::connect` (Rust) takes an optional `cwd:
  Option<&Path>` argument. The spawned MCP server subprocess
  inherits this directory as its current working directory.

### Changed

- **BREAKING (agent-block-mcp)**: `McpManager::connect` signature now
  includes a trailing `cwd: Option<&Path>` argument. Direct
  consumers of the `agent-block-mcp` crate must thread this through;
  pass `None` to preserve the previous behavior (subprocess inherits
  the parent process's CWD). Callers driven through
  `agent-block-core` are migrated transparently — `BlockConfig` and
  the rest of the `agent-block-core` SDK surface are unchanged,
  hence this ships as a patch bump.

### Fixed

- MCP server subprocesses spawned via `mcp.connect` from a Lua script
  now default their working directory to `BlockConfig.project_root`
  instead of silently inheriting whichever CWD the host process
  happened to have. This unbreaks servers that rely on path-based
  discovery (`git rev-parse --show-toplevel`, `Cargo.toml` lookup,
  etc.) when the host process is launched from a different directory
  than the Lua script's project root. The Lua side can override via
  `mcp.connect(name, cmd, args, { cwd = "/path" })`.

### Deprecated

### Removed

### Fixed

### Security

## [0.28.0] - 2026-06-29

### Added

- `BlockConfig.host_handler: Option<Arc<dyn Handler>>` — kind-agnostic
  single-sink fallback registered internally via `EventBus::on_any`.
  SDK-embed 1-shot callers can now receive script-emitted results
  without inventing or coordinating any `kind` string between the Lua
  source and their Rust code; the handler catches every event whose
  `kind` is not claimed by an entry in `host_handlers`. `host_handlers`
  remains for callers that actually need string-keyed routing
  (multi-source / multi-handler dispatch).

### Changed

- `ScriptSource::DefaultAgent` no longer leaks the private convention
  `"agent_result"` as its emit-kind label. The embedded invoker now
  emits under a deliberately neutral label (`"_"`) and SDK consumers
  are expected to register a single `host_handler` rather than to key
  a `host_handlers` entry on the previous literal. The `kind` chosen
  by the default invoker has no SDK-side meaning; consumers who
  actually need string-keyed routing should supply
  `ScriptSource::Inline` with their own invoker.

- `auto_serve_bus` no longer requires `host_handlers` to be non-empty:
  the background dispatcher is now also spawned when only
  `host_handler` is supplied, so the kind-agnostic sink works
  end-to-end with the embedded default invoker.

### Deprecated

### Removed

### Fixed

### Security

## [0.27.0] - 2026-06-28

### Added

- Embed the `compile_loop` StdPkg into `agent-block-core` so it is
  bundled in the published crate tarball and reachable via
  `require("compile_loop")` after `cargo install agent-block` (the
  binary previously only carried `agent` / `session` as embedded
  modules; coding loops required a workspace-root `blocks/` checkout).
  SDK consumers depending on `agent-block-core = "0.27"` get the same
  module without vendoring any Lua source.

### Changed

- The canonical home of the `compile_loop` Lua module is now
  `crates/agent-block-core/blocks/tools/compile_loop/` (moved from the
  workspace-root `blocks/`). Filesystem lookups via
  `BlockConfig.project_root.join("blocks")` still take precedence over
  the embedded copy when both are present, so repo-internal hot-reload
  workflows are unaffected.

### Deprecated

### Removed

### Fixed

### Security

## [0.26.0] - 2026-06-28

### Added

- `ScriptSource` / `PromptSource` / `SecretKeySource` source enums for
  `BlockConfig`. SDK consumers can now pass the Lua script as an inline
  string (`ScriptSource::Inline`), use the embedded default agent
  invoker (`ScriptSource::DefaultAgent`) so that supplying `prompt` /
  `context` alone runs `agent.run({prompt=_PROMPT, system=_CONTEXT})`
  and emits the result on `bus.emit("agent_result", r)`, supply a
  prompt/context payload as either a literal or a filesystem path
  resolved at `run()` start, and supply the mesh secret key as either a
  hex literal or an environment variable name read at `run()` start.
  No bundled Lua file is required for the common agent-invocation use
  case.

### Changed

- **BREAKING**: `BlockConfig` field shapes updated to clean up the
  CLI-derived payloads at the SDK boundary:
  - `script_path: PathBuf` → `script: ScriptSource`
  - `secret_key: Option<String>` → `secret_key: Option<SecretKeySource>`
  - `prompt: Option<String>` → `prompt: Option<PromptSource>`
  - `context: Option<String>` → `context: Option<PromptSource>`
  All filesystem reads / environment lookups are deferred to `run()`
  start. The CLI binary wraps the existing arguments into the new
  enums and is unchanged at runtime.

### Deprecated

### Removed

### Fixed

### Security

## [0.25.0] - 2026-06-28

### Added

- `BlockConfig.shutdown_token: Option<CancellationToken>` — SDK consumers
  spawning `run()` as a tokio task can now signal an out-of-band abort.
  When the token is cancelled the in-flight script is interrupted via
  the Isle's debug-hook cancel path, the auto-serve dispatcher (if any)
  is shut down, the standard shutdown sequence (MCP disconnect, Isle
  drivers) runs to release handles, and `run()` returns
  `Err(BlockError::Cancelled)`. Required for timeouts, parent-task
  cancellation propagation, and user-driven stop. Defaults to `None`
  (legacy behavior).
- `BlockError::Cancelled` variant raised by `run()` when an external
  `shutdown_token` fires.

### Changed

- `run()` no longer holds tracing `EnteredSpan` guards across `.await`
  points, making the returned future `Send`. SDK consumers can now
  `tokio::spawn(host::run(config))` instead of having to drive `run()`
  on a single-thread `LocalSet`. Span nesting (`init` / `execute` /
  `shutdown`) is lost; events still carry the `agent_block` /
  `script` fields.

### Deprecated

### Removed

### Fixed

### Security

## [0.24.0] - 2026-06-27

### Added

- `BlockConfig.auto_serve_bus: bool` — when `true` and host handlers are
  installed, `run()` spawns the EventBus dispatcher in the background for
  the duration of the script, then grace-drains and cancels it after the
  script returns. SDK-embed callers can now receive `bus.emit(kind,
  payload)` events at their host handlers without requiring the script
  to call `bus.serve()` (which blocks on SIGTERM/Ctrl+C and never
  returns under programmatic embedding). Mutually exclusive with
  Lua-side `bus.serve()` since the flag takes ownership of the
  EventBus before the script runs. Defaults to `false` (legacy
  behavior).

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [0.23.0] - 2026-06-27

### Added

- `BlockConfig.host_handlers: HashMap<String, Arc<dyn Handler>>` — SDK
  consumers can pre-install Rust-side EventBus handlers before the user
  script starts. Lua-side `bus.emit(kind, payload)` calls then dispatch
  to the supplied `Arc<dyn Handler>` instead of a Lua function, enabling
  programmatic capture of script output (e.g. Spawner adapters that
  fold LLM script results into a typed `WorkerResult`). Empty by
  default, so existing callers are unaffected at runtime; struct-literal
  callers must add the new field.

## [0.22.0] - 2026-06-27

### Added

- `bus.emit(kind, payload, id?)` Lua bridge — scripts can push fire-and-forget
  events into the host `EventBus`, enabling host-side subscribers (mesh /
  webhook / SDK consumers) to capture script-originated results
  programmatically without parsing stdout. `payload` is converted via
  `lua_to_json`; `id` defaults to a fresh UUID v4 when omitted.

### Changed

- **Split the single `agent-block` crate into a 4-crate workspace** to make the
  SDK reusable from downstream Rust applications without dragging in the CLI:
  - `agent-block-types` — `error` + `obs` (leaf, no agent-block-* deps)
  - `agent-block-mcp`   — rmcp wrapper + Lua↔JSON converters
  - `agent-block-core`  — host runtime + Lua stdlib bridge + EventBus
  - `agent-block`       — thin CLI bin on top of `core`
  Dependency direction is strictly `bin → core → mcp → types` with no cycles.
  Existing CLI surface (`agent-block -s <script.lua>` + flags) is unchanged.

### Deprecated

### Removed

### Fixed

### Security

## [0.20.0] - 2026-06-12

### Added

- `--prompt-file FILE` CLI flag (long only) — reads the file and injects its contents as the
  `_PROMPT` Lua global. Mutually exclusive with `--prompt`.
- `--context-file FILE` CLI flag (long only) — reads the file and injects its contents as the
  `_CONTEXT` Lua global. Mutually exclusive with `--context`.
- MCP tools connected via `agent.run({ mcp_servers = {...} })` are now automatically assigned to
  a tool group named after their server. Pass `tool_groups = { "outline" }` to filter the active
  tool set to a single MCP server, consistent with the MCP SEP-986 tool-name prefix grouping
  guidance and the `mcp__<server>__*` convention used by Claude Code.
- The four meta-tools registered by `enable_resources` / `enable_prompts`
  (`{server}__mcp_list_resources`, `{server}__mcp_read_resource`,
  `{server}__mcp_list_prompts`, `{server}__mcp_get_prompt`) now also carry the
  server name as their `group`, so they can be included or excluded via `tool_groups`
  along with that server's regular tools.

### Changed

- **Behaviour change**: MCP tools previously fell into the `"default"` group (i.e., no `group`
  field). They are now assigned `group = <server_name>`. Scripts that pass
  `tool_groups = { "default" }` will no longer receive MCP tools in their tool array; add the
  relevant server name(s) explicitly to restore them.
- MCP tool group resolution now honours a server-declared `_meta.group` field. When an
  MCP tool carries `_meta.group` (a non-empty string), that value is used as the group
  label instead of the server name. This allows a single MCP server to spread its tools
  across multiple named groups without renaming the server. Falls back to the server name
  when `_meta.group` is absent, empty, or a non-string type. Exposed as
  `agent._resolve_mcp_group(tool_json, server_name)` for testing.

## [0.19.0] - 2026-05-28

### Added

- `tool_choice` option for `agent.run()` — passes through to the Anthropic API body.
  Accepts `"auto"`, `"any"`, `"none"` (string → `{ type = str }` wrap) or a table
  like `{ type = "tool", name = "search" }` (direct pass-through). Omitting defaults
  to API auto behavior.
- Tool group support: `tool.register(name, schema, handler, { group = "..." })` accepts
  an optional 4th argument to assign tools to named groups. `tool.schema()` includes the
  `group` field in its output. `agent.run({ tool_groups = { "retrieval" } })` filters
  the tools array to only include tools from the specified groups. Tools without a group
  are assigned to `"default"`. Omitting `tool_groups` or passing an empty table includes
  all tools (backwards compatible).

## [0.18.0] - 2026-05-27

### Added

- `--prompt TEXT` CLI flag (long only; env `AGENT_BLOCK_PROMPT`) — injects the value as
  the `_PROMPT` Lua global. Scripts can pass it directly to `agent.run({ prompt = _PROMPT, ... })`.
  When the flag is omitted `_PROMPT` is `nil` (the existing "prompt is required" guard in
  `agent.run` fires as expected).
- `-c / --context TEXT` CLI flag (env `AGENT_BLOCK_CONTEXT`) — injects the value as the
  `_CONTEXT` Lua global. Canonical usage maps it to the system prompt field:
  `agent.run({ system = _CONTEXT, ... })`. When omitted `_CONTEXT` is `nil`.
- `tests/e2e_prompt.rs` + `tests/fixtures/prompt_flag.lua` — four E2E test cases covering
  `--prompt` long form, `-c` short form, both flags together, and neither flag (nil globals).

## [0.17.1] - 2026-05-25

### Fixed

- `std.ts.query` (raw path) — result rows are now returned in deterministic INSERT order
  when multiple data points share the same millisecond timestamp. `ORDER BY ts` is now
  `ORDER BY ts, rowid` so same-ms ties are broken by SQLite rowid (insertion sequence).
- `std.ts.last` and `std.ts.query` with `agg="last"` (no bucket) — the most-recent data
  point is now the last-inserted row among same-ms ties. `ORDER BY ts DESC LIMIT 1` is now
  `ORDER BY ts DESC, rowid DESC LIMIT 1` in both the `build_query_sql` path and the
  `make_last` closure. DDL, index, and Lua API surface are unchanged.

## [0.17.0] - 2026-05-25

### Added

- `blocks/lib/session` — cross-invocation conversation persistence StdPkg.
  Round-trips an `agent.run` messages array via `std.kv` (SQLite-backed)
  under namespace `_agent_block_session`. API: `session.load(id)` →
  messages array (empty `{}` when absent), `session.save(id, messages)`,
  `session.clear(id)` → boolean. Trim / compaction / summarisation are
  caller's responsibility — the block deliberately exposes raw
  load / save / clear only so persona / long-term memory concerns stay
  out of agent-block scope.
- `agent.run(opts.history)` — optional prior messages array (typically
  from `session.load`) prepended before the new user prompt so the LLM
  sees the full conversational thread. Non-table values are rejected
  with `ok=false / error="history must be a table (messages array)"`
  before any API call (guard before network).
- `examples/session_chat.lua` — driver illustrating the
  `AGENT_ID` + `AGENT_PROMPT` env-driven pattern (single-shot CLI
  invocation that participates in a persistent thread, restartable
  across process boundaries).
- `tests/e2e_session.rs` + `tests/fixtures/session_roundtrip.lua` —
  end-to-end round-trip test covering empty load, save / reload order
  preservation, clear (existing → true / missing → false), and id
  validation (empty / nil → reject).

### Notes

- Session backend is `std.kv` (SQLite under `~/.agent-block/kv.sqlite`);
  no new persistence primitive introduced — the block is a thin
  convention layer on existing infrastructure (Lua for logic, Rust
  for plumbing).
- CLI surface (`src/main.rs`) is unchanged. Identity is supplied by
  `os.getenv("AGENT_ID")` on the Lua side, consistent with the existing
  `AGENT_BLOCK_AGENT_ID` / `log_meta` convention. No `--state` / `--id`
  flags were added to `agent-block` itself.

## [0.16.0] - 2026-05-20

### Added

- `std.ts.append(series, value, tags?, at?)` — append a data point to a named
  time-series. `value` accepts both Lua numbers and tables; both are JSON-encoded in
  SQLite and decoded losslessly on query return (Crux C1 dual-type contract).
- `std.ts.query(series, opts)` — range query with optional tag AND-filter
  (`opts.tags` evaluated via SQLite `json_extract`, never serialised-string equality,
  Crux C2), aggregation (`opts.agg` ∈ {count, sum, avg, last}), time-bucketing
  (`opts.bucket_ms`; agg + no bucket = single aggregate, agg + bucket = bucketed,
  Crux C3), and pagination (`opts.limit`, `opts.offset`).
- `std.ts.last(series, tags?)` — retrieve the most-recent data point for a series,
  optionally filtered by tags using the same AND-conjunction as `std.ts.query`.
- `std.ts.register_tools()` — register `ts_append`, `ts_query`, and `ts_last` as
  LLM-callable tools (JSON Schema definitions; mirrors `std.kv.register_tools`).
- `bridge::config::ts_path()` — maps `AGENT_BLOCK_TS_PATH` / `AGENT_BLOCK_HOME` to
  the SQLite file path for the ts primitive (`:memory:` supported).
- `bridge::ts::register(lua, ctx)` — Rust registration function that runs DDL init
  (idempotent `CREATE TABLE IF NOT EXISTS ts …` + index) and installs all Lua surface
  functions into `std.ts`.
- `HostContext::ts_conn` / `HostContext::ts_interrupt` — `Arc<Mutex<rusqlite::Connection>>`
  and `Arc<rusqlite::InterruptHandle>` fields; follow the same pattern as the existing
  `sql_conn` / `sql_interrupt` / `kv_conn` / `kv_interrupt` fields.

## [0.15.0] - 2026-05-18

### Added

- `mcp.ping(server_name)` Lua API (Phase 5) — client→server keepalive with `Instant`-based
  latency_ms measurement. Returns `{ ok=true, latency_ms=N }` on success or
  `{ ok=false, error="..." }` on failure. Uses `send_request(ClientRequest::PingRequest(...))`
  via rmcp `Peer` (no dedicated `ping()` method in rmcp 1.4.0).
- `mcp.set_elicitation_handler(server_name, fn)` Lua API (Phase 4) — Register a Lua handler responding
  to server-originated `elicitation/create` requests (Form variant only). The callback receives
  `(server_name, message, schema_json)` and must return `{action="accept"|"decline"|"cancel",
  content=...}` (content required on accept, absent otherwise). Url variant is always declined
  without reaching the callback. Implemented via `impl ClientHandler::create_elicitation` override.
- `mcp.complete(server, ref, arg_name, arg_value)` Lua API (Phase 3) — MCP Completion typeahead outbound request. `ref` is `{type="ref/prompt", name=...}` or `{type="ref/resource", uri=...}`; dispatches at runtime to `Reference::for_prompt`/`for_resource`.
- `mcp.set_roots_handler(server_name, fn)` Lua API (Phase 2) — Register a Lua handler responding
  to server-originated `roots/list` requests. The server calls this when it wants to discover the
  client's filesystem roots. Implemented via `impl ClientHandler::list_roots` override.
- `mcp.notify_roots_list_changed(name)` Lua API (Phase 2) — Send a
  `notifications/roots/list_changed` notification to the named server (fire-and-forget).
- `mcp.list_resource_templates(name)` — new Lua API that lists resource URI templates exposed by
  an MCP server. Returns `{ ok=true, resource_templates=[{uriTemplate, name, ...}] }` on success
  or `{ ok=false, error="..." }` on failure. Return shape is structurally identical to
  `mcp.list_resources` (`ok` / array key / `error`). Crux: McpManager → rmcp
  `list_all_resource_templates` RPC path enforced; no stub or bypass permitted.
- `McpManager::list_resource_templates` (`src/mcp_client/mod.rs`) — Rust method backing the Lua
  API. Mirrors `list_resources` with `tracing::warn!` on unknown server, timeout, and RPC failure.
- Two in-process rich_tests added to `src/mcp_client/mod.rs`: `list_resource_templates_returns_all_templates`
  and `list_resource_templates_unknown_server_returns_error`. Use rmcp duplex `ServerHandler`
  pattern, consistent with existing `list_resources` and `list_prompts` test coverage.
- `examples/test_mcp_resource_templates.lua` — manual smoke example: `mcp.connect` →
  `mcp.list_resource_templates` → result log → `mcp.disconnect`.

## [0.14.0] - 2026-05-12

### Added

- `COMPILE_LOOP_LLM_TEMPERATURE` env var — overrides default `0.0` temperature for OpenAI
  provider in `compile_loop`. Resolution precedence: caller-supplied `opts.temperature` >
  env > default `0.0`. Anthropic provider unaffected (no temperature field). Improves
  Qwen reasoning determinism for compile_loop multi-turn tasks (escape hatch preserved).
- `failure_reason = "no_edits_applied"` — new BLOCKED state for bad stagnation
  distinguished from existing `"stagnation"`. Fires after `STAGNATION_WINDOW = 3`
  consecutive iterations with `edits_applied = 0` (LLM calls `read_file` / `run_verify`
  but never `edit_file` / SEARCH-REPLACE). Before BLOCKED, an explicit retry hint
  is injected to the LLM. `bad_stagnation_count` is `run_loop`-scoped (cumulative);
  `iter_edits_applied` is per-iter (reset). Crux: 3 candidates HONORED, no Anthropic regression.
- `tests/common/compile_loop_openai_mock_three_turn.rs` + matching fixture
  `tests/fixtures/compile_loop_openai_mock_three_turn.lua` — 3-turn OpenAI mock for
  multi-turn deterministic check. New e2e test `compile_loop_openai_mock_three_turn_converges`
  spawns 2 subprocesses (with `call_count` reset) and asserts both runs produce identical
  tool-call sequence + `COMPILE_LOOP_MOCK_PASS` + `call_count == 3` (deterministic across
  runs). 1-spawn fallback forbidden per Crux constraint.
- `blocks/tools/compile_loop/README.md` — new `## Qwen path operational notes` section
  documenting deterministic temperature, disable_thinking recommendation, bad vs good
  stagnation distinction, and cross-ref to proxy-side documentation for RunPod proxy
  ~30s cold-start timeout.

## [0.13.0] - 2026-05-11

### Added

- `examples/bin/subscribe_test_server.rs` — standalone binary example (`cargo run --example
  subscribe_test_server`) that exposes an HTTP MCP server with `resources.subscribe` capability.
  Enables shell-level positive smoke of the Resource Subscribe API without requiring an
  in-process test harness. Handler logic is lifted verbatim from
  `tests/e2e_mcp_resource_subscribe.rs`. Accepts `--port <N>` (default `0` = ephemeral) and
  `--interval <ms>` (default `0` = fire once on subscribe; `>0` = periodic notify loop).
  Prints `SUBSCRIBE_TEST_SERVER_URL=http://127.0.0.1:<port>/mcp` to stdout for shell consumers.
- `[[example]]` entry for `subscribe_test_server` in `Cargo.toml` (explicit path under
  `examples/bin/`; dev-dependencies used as-is, no `required-features` needed).
- `docs/runbooks/e2e-mcp-resource-subscribe.md` — split into three separate numbered steps:
  Step 1 (in-process `cargo test`), Step 2 (shell positive smoke against new binary), and
  Step 3 (shell negative smoke against a server without subscribe capability, e.g. `outline-mcp`).

## [0.12.0] - 2026-05-10

### Added

- `docs/architecture/agent-state-primitives.md` — design draft cataloging current
  KV / SQLite primitive contract and proposed Data Primitive Futures along 4 axes
  (Storage / Knowledge / Coordination / External). Includes Notification / Watch
  Convention (§2.6) and the existing-primitive gap entry for MCP Resource Subscribe
  (§3.7) that this release implements.
- `docs/runbooks/e2e-mcp-resource-subscribe.md` — runbook covering positive
  (`cargo test --test e2e_mcp_resource_subscribe`) and negative (shell smoke
  against an MCP server without `resources.subscribe` capability, e.g.
  `outline-mcp`) verification of the 6 new APIs.
- `mcp.subscribe_resource(server, uri)` — send a `resources/subscribe` RPC to the named
  MCP server for the given resource URI. Returns `{ ok=true }` on success or
  `{ ok=false, error="..." }` on timeout / protocol failure. Requires the server to declare
  the `resources.subscribe` capability.
- `mcp.unsubscribe_resource(server, uri)` — send a `resources/unsubscribe` RPC to
  stop receiving change notifications for the given URI. Same return shape as
  `subscribe_resource`.
- `mcp.on_resource_update(server, callback)` — register a per-server Lua callback for
  `notifications/resources/updated` events. `callback(ev)` is called with
  `ev = { type="resource_update", server, uri }`. Handler must be a pure Lua function;
  execution errors are logged at `warn` and the notification is dropped.
- `mcp.on_resources_list_changed(server, callback)` — register a per-server Lua callback
  for `notifications/resources/list_changed` events. `callback(ev)` is called with
  `ev = { type="resources_list_changed", server }`. Same handler contract as
  `on_resource_update`.
- `mcp.on_tools_list_changed(server, callback)` — register a per-server Lua callback for
  `notifications/tools/list_changed` events. `callback(ev)` is called with
  `ev = { type="tools_list_changed", server }`.
- `mcp.on_prompts_list_changed(server, callback)` — register a per-server Lua callback
  for `notifications/prompts/list_changed` events. `callback(ev)` is called with
  `ev = { type="prompts_list_changed", server }`.
- `examples/mcp_resource_subscribe.lua` — runnable smoke-test demonstrating the full
  subscribe → callback-fire round-trip against a live MCP server with resource-subscribe
  capability.
- E2E test `mcp_resource_subscribe_round_trip` in `tests/e2e_mcp_resource_subscribe.rs`:
  in-process MCP server with `enable_resources_subscribe()` capability, verifies that
  `subscribe_resource` succeeds, a server-side `notify_resource_updated` push fires the
  registered Lua `on_resource_update` callback with the correct `uri` payload, and
  `unsubscribe_resource` succeeds. All four `ClientHandler` notification overrides
  (`on_resource_updated`, `on_resource_list_changed`, `on_tool_list_changed`,
  `on_prompt_list_changed`) use the existing mpsc channel (cap=128) + per-server global
  callback table dispatch pattern, identical to the `on_progress` / `on_log` implementation.

## [0.11.1] - 2026-05-10

### Added

- `AGENT_BLOCK_DEBUG_RAW=1` env hook — when set, `compile_loop` dumps raw assistant
  responses for debugging visibility (no API change; opt-in via env var).

### Fixed

- `compile_loop` — stagnation detection threshold corrected: `is_stagnant_v2` now requires
  all `STAGNATION_WINDOW` (= 3) consecutive hashes to be identical before declaring
  stagnation, up from the previous "2-of-3" condition that fired after only a single
  repeated pair (`blocks/tools/compile_loop/init.lua`).
- `compile_loop` — `sr_history` is now appended on every SR attempt regardless of outcome.
  Previously, successful SR returns (`rr.ok=true`) never updated `sr_history`, so stagnation
  detection operated on a biased sample that excluded all successful iterations.
- `compile_loop` — `modified_files` is now populated on every return path in the multi-file
  SR processing block. Previously, all failure-path returns omitted the field and silently
  discarded the `new_contents_map` produced by `iterate_files`, causing the wrapper to
  report `edits_applied=0` even when file edits had been written to disk.

## [0.11.0] - 2026-05-06

### Removed

- `compile_loop.make()` の `conf.register` opt を削除。`register = false` を渡すと
  `extra_tools` 経由 tool が `dispatch_tool` の registry 経路から見えなくなり
  'tool not found' を引き起こすため、`tool.register` を常時呼び出す元の挙動に戻す。
  代わりに `build_tools` に first-wins dedup を追加して duplicate tool エラーを防止し、
  `dispatch_tool` に `extra_tools` handler への直接 fallback 経路を追加して
  registry 非依存の dispatch wiring を確立する。

### Added

- `blocks/tools/compile_loop` — new Tool factory block (`blocks/tools/compile_loop/init.lua`).
  Primary surface: `compile_loop.make(conf)` returns a `tool_def = {name, schema, handler}`
  that can be passed directly to `agent.run({extra_tools = {tool_def}})`. The compile-and-fix
  loop logic (previously inside `coding_agent`) now lives here.
  - **`compile_loop.make(conf)`** — factory function. `conf.runner` (function) is required;
    `conf.llm` is optional and inherits the parent agent's provider/model/api_key at call
    time when omitted (Crux #2: `_AGENT_LLM_CTX` stack resolution).
  - **Tool input** (`spec`, `target_file`, `lang?`) is supplied by the calling LLM at tool-call
    time; factory `conf` fixes the runner and LLM policy at registration time.
  - **Output filter**: handler output JSON never contains `code` or `history` fields
    to prevent caller context contamination.
  - **Stagnation detection**: when `STAGNATION_WINDOW = 3` consecutive iterations produce
    identical runner `stderr`, the loop gives up immediately (`failure_reason = "stagnation"`).
  - **Verdict Gate**: loop exits with `ok=true` on first runner PASS; gives up with
    `failure_reason = "max_iters"` when the iteration ceiling is reached.
  - **Structured result**: `{ ok, iters, summary, failure_reason?, last_error?, artifact_path }`.
  - **Provider support**: `"anthropic"` and `"openai"`-compatible endpoints (vLLM, llama.cpp,
    etc.) are both fully implemented with the same field set
    (`provider`, `base_url`, `api_key`, `api_key_env`, `model`, `max_tokens`, `temperature`,
    `disable_thinking`, `timeout`).
  - **Side-effect**: `tool.register(name, schema, handler)` is called by `make()` so the
    returned `tool_def.handler` and the registry entry are identity-equal.
- `agent._llm_ctx_top()` — internal function (module-level, not public API). `agent.run()`
  now pushes `{provider, base_url, api_key, api_key_env, model}` onto a module-level
  `_AGENT_LLM_CTX` stack at call entry and pops it on return (both normal and error paths via
  `pcall`). `compile_loop` handlers call `agent._llm_ctx_top()` at tool-dispatch time to
  inherit the parent's LLM credentials when `conf.llm` is omitted.
- 5 examples rewritten to the new `compile_loop.make()` + `agent.run({extra_tools={...}})`
  API. All references to `coding_agent.run()` and `coding_agent.register_tool()` have been
  removed from their call paths:
  - `examples/test_compile_loop_parent.lua` — Anthropic Haiku parent calls the
    `compile_loop` tool with a Qwen child LLM; exercises the full tool-registry →
    child-loop → structured-result round-trip.
  - `examples/test_anthropic_compile_loop.lua` — Anthropic Haiku parent + child; verifies
    Crux #2 (LLM inheritance when `conf.llm` is omitted from `compile_loop.make()`).
  - `examples/test_qwen_compile_loop.lua` — OpenAI-compatible (Qwen) child LLM via
    `agent.run({extra_tools={compile_loop.make(...)}})`.
  - `examples/test_qwen_compile_loop_lust.lua` — Qwen child; lust spec target.
  - `examples/test_qwen_compile_loop_rust.lua` — Qwen child; cargo test runner.
- `examples/test_anthropic_compile_loop_pytest.lua` — new example: Anthropic parent +
  inline `pytest_runner` that wraps `python3 -m pytest <file> --tb=short` via `io.popen`.
  Pass judgement requires exit code 0 **and** at least one `"N passed"` count in stdout
  (`%d+ passed` pattern; exit-code-only is insufficient to reject "no tests collected").
  pytest absence is detected at startup via `python3 -m pytest --version` and exits with
  code 2 (skip signal) rather than propagating an io.popen error.
- README: added **External runner examples** mini-table under the `compile_loop` Provider
  support section, listing all 6 example files with their runner kind and provider.
- `blocks/tools/compile_loop` Anthropic path now reads `opts.base_url` instead of using a
  hardcoded endpoint. When `opts.base_url` is supplied the Anthropic client forwards it
  as the base URL (`(opts.base_url or "https://api.anthropic.com") .. "/v1/messages"`),
  matching the existing OpenAI path behaviour. Existing callers that omit `base_url` are
  unaffected (falls back to `"https://api.anthropic.com"`).
- E2E tests `compile_loop_openai_mock_iterates_until_pass` and
  `compile_loop_anthropic_mock_iterates_until_pass` in `tests/e2e_compile_loop.rs`:
  in-process axum mock servers (OpenAI `/chat/completions` and Anthropic `/v1/messages`)
  return broken code on the first call and fixed code on the second, verifying that the
  compile-and-fix loop iterates exactly twice before passing. Both tests carry no
  `#[ignore]` and pass without `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` present
  (`api_key="dummy"` is injected inline). Supporting infra:
  `tests/common/compile_loop_openai_mock.rs`,
  `tests/common/compile_loop_anthropic_mock.rs`,
  `tests/fixtures/compile_loop_openai_mock.lua`,
  `tests/fixtures/compile_loop_anthropic_mock.lua`.
- `blocks/tools/compile_loop` now emits `ab.obs` structured log events (`iter_start`, `iter_result`,
  `converged`, `stagnation`, `max_iters_reached`) gated by `AGENT_BLOCK_LLM_DUMP=meta|full`.
  Event lines use the fixed-order `prefix=ab.obs event=<name> component=compile_loop key=value`
  format identical to the agent block's obs schema. Existing tests are unaffected (default `off`).
  New e2e test `compile_loop_anthropic_mock_emits_obs_events` in `tests/e2e_compile_loop.rs`
  validates the PASS-path events (`iter_start`, `iter_result`, `converged`) with
  `predicate::str::contains`.
- `blocks/tools/compile_loop` — Add multi-file mode to compile_loop block (`target_files` list,
  path-aware SEARCH/REPLACE parser with `<<< path=... >>>` headers, mode-toggle runner
  signature: single-file `runner(path: string)` / multi-file `runner(paths: list<string>)`).
  `target_file` (string) and `target_files` (list) are mutually exclusive; both forms
  normalise to an internal list. Multi-file mode requires `edit_mode = "diff"`. Return
  shape gains `modified_files: list<string>` for multi-file callers; `artifact_path` is
  `nil` in multi-file mode. New e2e test
  `compile_loop_diff_multi_anthropic_mock_iterates_until_pass` in
  `tests/e2e_compile_loop.rs` validates a 2-file simultaneous edit scenario.
- `blocks/tools/compile_loop` — OpenAI path now fully supports multi-file lazy-load
  (`read_file` tool dispatch loop, sliding window K=3, stderr trim). Previously the
  `llm_call` OpenAI branch returned early before processing `tool_calls`, making multi-file
  lazy-load a no-op on that path. Now the branch: (a) converts messages to OpenAI wire
  format (`tool_calls` / `role:"tool"` + `tool_call_id`), (b) normalises the response into
  the internal `tool_use_blocks` shape so the existing provider-agnostic `run_loop` dispatch
  loop and K=3 sliding window run unchanged, (c) strips `stderr` from `read_file` responses.
  The `run_loop` guard that skipped tool dispatch on the OpenAI path is removed.
  Helper functions (`compile_loop_convert_messages_to_openai`,
  `compile_loop_normalize_openai_response`, `compile_loop_map_finish_reason`) are file-local
  duplicates of the corresponding helpers in `blocks/agent/init.lua`; no shared module is
  extracted (design decision: isolation over abstraction).
- `examples/test_openai_compile_loop_multi_lazy_load.lua` — new e2e mock that exercises the
  OpenAI path for multi-file lazy-load: mock LLM requests `read_file` for two files across
  two turns, then produces a SEARCH/REPLACE patch that causes the runner to pass. Mirrors
  the structure of `examples/test_anthropic_compile_loop_multi_lazy_load.lua`.
- `blocks/tools/compile_loop` — read-and-distill subloop for large files in multi-file lazy-load
  mode. When `read_file` is called on a file whose byte length exceeds `READ_FILE_FULL_THRESHOLD`
  (default 10 000 chars), the block splits the file into line-based chunks (`DISTILL_CHUNK_LINES`
  default 200 lines, boundary-adjusted to avoid splitting mid-function) and calls the child
  LLM once per chunk (`tools = nil`, provider-agnostic path identical to the outer loop) to
  produce a compact digest. Digests are gathered into a digest string and a line-index table
  (`"L1-50: ...\nL51-180: ..."` format) and returned as the `read_file` tool result. Files
  below the threshold are returned verbatim as before (zero behaviour change on the existing
  path). Key design points:
  - **`mf_state.file_digest[path]` cache** — digest and mtime are stored in the per-run
    `mf_state` table at the same scope as `sr_digest_prev`. The cache survives the per-iteration
    state rebuild that resets `last_err` and `sr_digest_prev`; it is never cleared at iteration
    boundaries (Crux §1: per-iter file cache survives reset).
  - **`file_digest_refresh` 4-value mode** — `"auto"` (mtime match + TTL), `"always"` (never
    cache), `"files"` (mtime match only), `"manual"` (use cache regardless of mtime). Default
    `"auto"`. Borrowed from Aider `--map-refresh` catalogue.
  - **`call_distill_llm`** resolves `provider`, `model`, `base_url` from `conf` directly so
    it uses the same provider-agnostic call path as the outer compile loop; no model or
    provider name is hardcoded (Crux §2: distill subloop is provider-agnostic).
  - **Chunk importance ordering** for the binary-search packing step: (1) chunks whose line
    range overlaps `mf_state.last_err` file:line reference, (2) chunks containing
    `conf.target_func` (new optional field, default nil), (3) document order. The binary
    search packs the top-K chunks within `DISTILL_DIGEST_MAX_CHARS` at 15% tolerance
    (borrowed from Aider `repomap.py`).
- `blocks/tools/compile_loop` — new `read_file_range` LLM-callable tool. The LLM calls
  `read_file_range(path, line_start, line_end)` to retrieve verbatim source lines from any
  file in the `target_files` allowlist. The handler reads directly via `io.open` without
  passing through the distillation path regardless of file size (Crux §3: verbatim range
  access after distill). Guards: `target_files` allowlist, `1 <= line_start <= line_end`,
  `line_end - line_start + 1 <= READ_FILE_RANGE_MAX_LINES` (default 500). The tool schema
  description explicitly says "Use this after read_file returned a distilled digest, to fetch
  a specific section. 1-indexed, inclusive." so the LLM understands the intended workflow.
- E2E mock tests for the distill subloop in `tests/e2e_compile_loop.rs`:
  `compile_loop_distill_openai_mock_iterates_until_pass` and
  `compile_loop_distill_anthropic_mock_iterates_until_pass` use a shared mock server
  (`tests/common/compile_loop_distill_mock.rs`) that stubs both Anthropic `/v1/messages` and
  OpenAI `/chat/completions` endpoints. The mock distinguishes distill calls (request body
  has no `tools` field and prompt contains the distill signature phrase) from outer compile
  loop calls. A third test `compile_loop_read_file_range_verbatim` exercises the
  `read_file_range` verbatim path via `tests/fixtures/compile_loop_distill_range_mock.lua`.
  All three tests run without external API keys (`api_key="dummy"`).
- New module-level constants in `blocks/tools/compile_loop/init.lua`:
  `READ_FILE_FULL_THRESHOLD` (10 000), `DISTILL_CHUNK_LINES` (200),
  `DISTILL_DIGEST_MAX_CHARS` (4 000), `DISTILL_CHUNK_DIGEST_MAX_CHARS` (400),
  `CACHE_AUTO_TTL_SEC` (10), `READ_FILE_RANGE_MAX_LINES` (500).
- New optional `conf` field **`conf.target_func`** (string, default nil) for `compile_loop.make`.
  When provided, chunks containing this function name are promoted to priority 2 in the distill
  importance ordering. Existing callers that omit the field are unaffected (Lua nil-field access
  returns nil without error).

### Changed

- `blocks/tools/coding_agent` reduced to a thin backward-compatible facade (~155 lines) over
  `blocks/tools/compile_loop`. `coding_agent.run(opts)` and `coding_agent.register_tool(opts)`
  remain available but delegate internally to `compile_loop.make()`.
  - **Breaking**: `coding_agent.run()` return shape is now
    `{ ok, iters, summary, failure_reason?, last_error?, artifact_path }`.
    Fields `code` and `history` are no longer returned (accepted breaking change; existing
    5 examples have all been updated to the new API).
  - `runner_kind` string dispatch (`"lua"` / `"cargo"`) remains in the `coding_agent` facade
    only; `compile_loop` itself accepts only a runner function (`conf.runner`).
  - `coding_agent.register_tool()` now returns the registered tool name instead of the
    `tool_def` table.

### Fixed

- `blocks/agent` — `build_tools` now applies first-wins dedup across `lua_tools → mcp_tools →
  extra_tools` in that order, preventing duplicate tool entries when the same tool name appears
  in multiple sources (e.g. registered via `tool.register` and also passed via `extra_tools`).
- `blocks/agent` — `dispatch_tool` now holds a direct `extra_tools_map` fallback path
  (`extra_tools_map[name].handler(input)`) between the MCP path and the registry (`tool.call`)
  path. This means `extra_tools` handlers are dispatched correctly even when the tool is not
  registered in the global registry, making dispatch wiring registry-independent.
- `blocks/agent` — `build_tools` now flattens `extra_tools` entries that use the
  `compile_loop.make()` return shape (`{name, schema={description, input_schema}, handler}`)
  into the Anthropic flat form (`{name, description, input_schema}`), preventing
  `unsupported type for JSON conversion` errors when passing `compile_loop` tools
  via `agent.run({extra_tools = {...}})`. Already-flat entries pass through unchanged.

## [0.10.0] - 2026-04-28

### Added

- `agent.run()` now accepts `provider = "openai"` to route LLM calls to any
  OpenAI-compatible endpoint (vLLM, llama.cpp, OpenRouter, RunPod, etc.) while
  keeping `provider = "anthropic"` (or absent) as the unchanged default path.
  New opts: `provider` (`"anthropic" | "openai"`, default `"anthropic"`),
  `base_url` (per-call endpoint override; default for openai is
  `https://api.openai.com/v1`), `api_key` (inline key, bypasses env lookup),
  `api_key_env` (custom env-variable name; defaults: `ANTHROPIC_API_KEY` /
  `OPENAI_API_KEY`).
- OpenAI response normalizer converts `choices[0].message.tool_calls[]` to the
  internal Anthropic-shape `tool_use` content-block format so the ReAct loop
  and all `dispatch_tool` call sites require zero modification.
- `cache_control`, `context_management`, and `context_management_config` are
  Anthropic-only: when `provider = "openai"` any of these opts emit a single
  `warn`-level log line (`agent: <field> is anthropic-only; ignored for
  provider=openai`) and are silently excluded from the request body / headers.
  They remain fully operative for the Anthropic provider.
- `tool_calls[].function.arguments` JSON-parse failures in OpenAI responses are
  surfaced as `is_error = true` tool-result blocks fed back to the model for
  self-correction rather than silently dropped or causing a loop abort.
- E2E test `openai_provider_mock_tool_dispatch` in `tests/e2e_agent.rs`:
  in-process axum mock server returns a well-formed OpenAI completion with a
  single tool call, verifying that the ReAct loop dispatches the tool and
  collects the result correctly end-to-end. Runs in CI without `#[ignore]`.
- `examples/test_qwen_openai.lua` — OpenAI-compat smoke test against a self-hosted
  Qwen vLLM endpoint (`QWEN_BASE_URL` / `OPENAI_API_KEY` from env). Verifies
  ReAct tool dispatch + final content end-to-end on real hardware.
- `examples/test_provider_switch.lua` — single `agent.run()` block that flips
  between Anthropic (Haiku) and OpenAI-compat (Qwen vLLM) via `AGENT_PROVIDER`
  env, demonstrating that `tool.register` handlers and the ReAct loop are
  zero-modified across providers.

- `examples/echo_mcp_server` — standalone MCP reference server (stdio + HTTP) exposing tools
  (`echo`, `slow_echo`), resources, prompts, logging, and sampling for smoke-testing the
  agent-block MCP bridge. Run with `cargo run --example echo_mcp_server -- --help`.
- `mcp.connect_http(name, url, opts)` — connect to an MCP server over HTTP/SSE transport.
  `opts.transport = "sse" | "http"` selects SSE or Streamable HTTP (default `"http"`).
  `opts.headers` table is forwarded as request headers.
- `mcp.list_resources(name)` — list resources exposed by an MCP server.
  Returns `{ ok=true, resources=[{uri, name, description, mimeType, ...}] }`.
- `mcp.read_resource(name, uri)` — read a single resource by URI.
  Returns `{ ok=true, contents=[{uri, mimeType, text|blob}] }`.
- `mcp.list_prompts(name)` — list prompt templates exposed by an MCP server.
  Returns `{ ok=true, prompts=[{name, description, arguments}] }`.
- `mcp.get_prompt(name, prompt_name, args)` — retrieve a rendered prompt.
  Returns `{ ok=true, description, messages=[{role, content}] }`.
- `mcp.on_progress(name, handler)` — register a per-server Lua callback for
  `notifications/progress` events. `handler(token, progress, total, message)` is called
  on each progress notification from the named server. The handler must be a pure Lua
  function (C functions / Rust closures are rejected). Handler execution errors are
  logged at `warn` level and the notification is dropped rather than crashing the runtime.
- `mcp.on_log(name, handler)` — register a per-server Lua callback for
  `notifications/message` (MCP log) events. `handler(level, logger, data)` is called for
  each log notification from the named server. When no handler is registered the
  notification is forwarded to the Rust `tracing` target `"lua"` (same target as `log.*`)
  at the mapped level (debug → DEBUG, info/notice → INFO, warning → WARN,
  error/critical/alert/emergency → ERROR). Handler must be a pure Lua function;
  execution errors are logged at `warn` level and the notification is dropped.
- `mcp.cancel(name, request_id)` — send a `notifications/cancelled` notification to the
  named server for the given `request_id`. This is also fired automatically when
  `mcp.call` times out, so explicit use is only needed for manual cancellation flows.
  Failures are logged at `warn` level (fire-and-forget contract).
- `mcp.set_sampling_handler(server_name, handler)` — register a per-server Lua function
  to respond to `sampling/createMessage` requests from MCP servers. The runtime calls
  `handler(params)` where `params` matches the MCP `CreateMessageRequest` shape; the
  return value must be a table matching `CreateMessageResult`
  (`{ model, stop_reason, role, content }`). When no handler is registered the server
  receives `method_not_found` (existing default behaviour). Handler errors are returned
  to the server as `internal_error`. The signature takes `server_name` so each server
  can use a different LLM policy; a global singleton form is intentionally not provided
  to avoid multi-server dispatch collisions.
- `agent.run()` `mcp_servers` entries now accept an HTTP form:
  `{ name = "myserver", url = "https://…/mcp", transport_opts = { transport = "sse" } }`.
  When `url` is present `mcp.connect_http` is used; when `command` is present the
  existing stdio path is used. Both forms coexist in the same `mcp_servers` list.
- `agent.run({ sampling = fn })` — pass a Lua function as `opts.sampling` to
  automatically register it as the sampling handler for every MCP server connected in
  that `agent.run` call (calls `mcp.set_sampling_handler(srv.name, fn)` per server).
- `mcp.server_info(name)` — return the server's `InitializeResult` as a Lua table
  (`{ ok=true, server_info={...} }`). Exposes `capabilities`, `serverInfo`, and protocol
  version fields from the MCP handshake result.
- `agent.run({ enable_resources = true })` — automatically register
  `{server}__mcp_list_resources` and `{server}__mcp_read_resource` as LLM-callable tools
  for each connected server that declares the `resources` capability. Default `false`;
  capability-absent servers are silently skipped (logged at `info`).
- `agent.run({ enable_prompts = true })` — automatically register
  `{server}__mcp_list_prompts` and `{server}__mcp_get_prompt` as LLM-callable tools for
  each connected server that declares the `prompts` capability. Default `false`; same
  silent-skip behaviour as `enable_resources`.
- `agent.run({ on_progress = fn(ev) })` — register a Lua callback for progress
  notifications from all connected MCP servers. The callback receives an envelope table
  `{ type="progress", server, token, progress, total, message }`. No capability gate.
  Callback errors are swallowed and logged at `warn`.
- `agent.run({ progress_to_log = true })` — bridge progress notifications to `log.info`
  automatically. Ignored when `on_progress` is set (callback takes priority). Default
  `false`.
- `agent.run({ on_log = fn(ev) })` — register a Lua callback for log notifications from
  servers that declare the `logging` capability. Envelope:
  `{ type="log", server, level, logger, data }`. Servers without logging capability are
  silently skipped (logged at `info`). Callback errors are swallowed and logged at `warn`.
- `agent.run({ log_to_stderr = true })` — bridge server log notifications to
  `log.debug|info|warn|error` by severity. Ignored when `on_log` is set. Logging
  capability gate applies. Default `false`.

### Fixed

- `on_log` callback wrapper in `blocks/agent/init.lua`: added `logger = logger or ""`
  and `data_json = data_json or ""` nil-guards before envelope construction to prevent
  nil-concat crashes if argument positions shift in future refactors.
- Nil-concat crash in `__mcp_dispatch_progress` / `__mcp_dispatch_log` glue when
  `opts.on_progress` / `opts.on_log` is passed to `agent.run()`.
  Root cause: the wrapper closures registered by `connect_mcp_servers` captured `user_cb`
  and `sn` as Lua upvalues; after bytecode dump/reload across the handler Isle VM boundary
  all captured upvalues are reset to nil, so `pcall(nil, ev)` always failed and the
  subsequent `.. sn ..` concat in the error path crashed with
  `attempt to concatenate a nil value (upvalue '?')`.
  Fix: two new internal bridge functions (`mcp._store_progress_ucb` /
  `mcp._store_log_ucb`) load the user callback onto handler Isle under dedicated
  `__mcp_user_progress_cbs` / `__mcp_user_log_cbs` globals (no dispatch-registry entry).
  The envelope wrappers now read `user_cb` from those globals using only function
  parameters and `_ENV` globals — no captured upvalues.
- Belt-and-suspenders nil-guards added to the `__mcp_dispatch_progress` and
  `__mcp_dispatch_log` Lua glue strings (handler.rs): `total or "0"`, `message or ""`,
  `logger or ""`, `data_json or ""` are applied before forwarding to the handler so that
  any future regression in the Rust-side normalisation path cannot reach user callbacks
  with nil values.
- `McpManager::call_tool` now enables progress notifications by relying on rmcp's
  `AtomicU32ProgressTokenProvider`, which auto-attaches a counter-based `progressToken`
  when an `on_progress` handler is registered for the target server.

### Changed

- `src/mcp_client.rs` split into `src/mcp_client/mod.rs` + `src/mcp_client/handler.rs` module.
  All existing public API (`connect`, `list_tools`, `call_tool`, `disconnect`, `disconnect_all`,
  `new`, `with_rpc_timeout`) is unchanged. No Lua-visible behaviour change.
- `RunningService<RoleClient, ()>` unit handler replaced with
  `RunningService<RoleClient, AgentBlockClientHandler>` across all server connections.
  For this release all notification methods remain the default no-ops from rmcp;
  progress / log / sampling callback wiring is deferred to subsequent subtasks.
- `rmcp` feature flags expanded: `client-side-sse` and `transport-streamable-http-client`
  added to `Cargo.toml` (no transport code activated yet; enables Subtask 2 HTTP connect).
- Progress notifications now carry the rmcp-assigned counter `progressToken`; the
  `on_progress` callback receives it in `ev.token`. Calls to servers without a
  registered handler are unaffected.

### Security

- `sanitize_url` path: URL redaction now handles edge cases where embedded credentials
  appear in non-standard positions. The existing `[UNPARSEABLE]` fallback on `Url::parse`
  failure (introduced in 0.8.0) is retained.

## [0.8.0] - 2026-04-24

### Added

- Vendored `lshape` package under `blocks/lib/lshape/` so `require("lshape")`
  works out of the box in agent scripts, including `lshape.luacats` codegen.
- New E2E coverage `tests/e2e_lshape.rs` + fixture `tests/fixtures/lshape_require.lua`
  to verify the vendored module loads and basic schema + LuaCATS paths execute.
- Trace context design docs and rollout checklist:
  - `docs/architecture/trace-context.md`
  - `docs/runbooks/trace-rollout-checklist.md`
- Trace context propagation across runtime bridges:
  - `http.request` auto-injects `x-trace-id` / `x-run-id` / `x-agent-id` / `x-agent-name`
    (user-provided headers win; no override).
  - `mcp.call` and `mesh.send` / `mesh.request` inject `__ab_obs` metadata
    (`trace_id`, `run_id`, `agent_id`, `agent_name`) when not already provided.
- Unified structured observability logs (`prefix=ab.obs`) for bridge events:
  - `component=http`: `http_request`, `http_response`
  - `component=mcp`: `mcp_call`, `mcp_result`
  - `component=mesh`: `mesh_send`, `mesh_request`
  - `component=tool`: `tool_register`, `tool_call`, `tool_result`
- New cross-bridge trace correlation E2E:
  - `tests/e2e_obs.rs`
  - `tests/fixtures/obs_trace_e2e.lua`
- Process-scoped auto-generated `agent_id` (UUID v4) fallback in
  `obs_context` when neither `AGENT_BLOCK_AGENT_ID` ENV nor a caller-provided
  fallback is present. Semantic scope "one agent-block execution = one
  agent_id" is documented in RustDoc, conceptually coarser than `run_id`.

### Changed

- LLM structured dump lines now emit unified `ab.obs component=llm` entries.

### Fixed

- `sanitize_url` now returns `"[UNPARSEABLE]"` on `Url::parse` failure
  instead of echoing the raw input, closing a potential secret-leak path
  for malformed URLs with embedded credentials.

### Breaking Changes

- BREAKING(obs): remove `ab.llm` legacy log line; all LLM traces now emit as `ab.obs component=llm`. The legacy line was introduced just before v0.1 and is superseded before external consumers could depend on it.

## [0.7.1] - 2026-04-23

### Added

- Structured LLM dump logging controls in `blocks/agent`: `AGENT_BLOCK_LLM_DUMP=off|meta|full`, `RUST_LOG` fallback to `meta`, production downgrade guard via `AGENT_BLOCK_ENV` (`full` → `meta` unless `AGENT_BLOCK_LLM_DUMP_ALLOW_PROD=true`), and always-redacted auth headers (`x-api-key` / `authorization`) in dump payloads.
- Fixed-order `key=value` LLM dump lines with a unique marker (`prefix=ab.llm`) and per-call events (`request` / `response` / `summary`) including correlation fields (`call`, `turn`, `iter`) and runtime signals (`latency_ms`, `stop_reason`, usage totals, tool-use count, context edit count).
- External log metadata injection for `agent.run()` via `log_meta = { trace_id, agent_id, agent_name, run_id }` with ENV fallbacks (`AGENT_BLOCK_TRACE_ID`, `AGENT_BLOCK_AGENT_ID`, `AGENT_BLOCK_AGENT_NAME`, `AGENT_BLOCK_RUN_ID`). Deprecated compatibility fallback maps `task_id` / `AGENT_BLOCK_TASK_ID` to `trace_id`.
- New runnable example `examples/test_agent_log_meta.lua` and ignored E2E coverage `agent_run_emits_structured_meta_logs` to verify structured meta-log output.
- Maintainer convenience recipes in `justfile`: `demo-llm-meta` and `e2e-llm-meta`.

### Changed

- `llm_call` API error strings no longer include raw response bodies (`API error <status>` only) to reduce accidental sensitive-data propagation through caller logs.

## [0.7.0] - 2026-04-19

### Added

- `blocks/agent` ReAct loop now enables Anthropic server-side context editing by default (`clear_tool_uses_20250919`, beta header `context-management-2025-06-27`). Default config: `trigger = 80_000` input tokens, `keep = 3` most-recent tool uses, `clear_at_least = 10_000` input tokens. Rationale: prior behaviour hit the model input-tokens ceiling and the ReAct loop stopped with a plain API error; with rolling tool-use eviction the loop continues past the trigger threshold. Works on Claude Sonnet 4 / Sonnet 4.5 / Haiku 4.5 / Opus 4 / 4.1 / 4.5 per Anthropic's context-management docs.
- `agent.run()` gains two additive opts for controlling the above:
  - `context_management` (bool, default on) — pass `false` to opt out completely (no beta header and no `body.context_management` is sent).
  - `context_management_config` (table) — replaces the default config entirely (no partial merge). The table is forwarded as `body.context_management`, so its shape matches the Anthropic request body: `{ edits = { { type = "clear_tool_uses_20250919", trigger = { type, value }, keep = { type, value }, clear_at_least = { type, value }, exclude_tools = { ... } }, ... } }`.
- `on_turn` callback payload gains an additive `context_management` key that forwards `response.context_management` from the Anthropic API (shape: `{ applied_edits = { { type = "clear_tool_uses_20250919", cleared_tool_uses = N, cleared_input_tokens = N }, ... } }`). When the server did not fire any edit on a given turn the key is absent; callbacks should nil-guard before indexing `applied_edits`. Existing callbacks that ignore unknown keys are unaffected.

## [0.6.0] - 2026-04-18

### Added

- EventBus infrastructure landing (Subtask 1 of 4) — pure-Rust core types for an upcoming reactive / long-running agent mode. New `src/bus/` module: `Event` struct (kind / id / payload / meta + `oneshot` ack sender), `Source` async trait, `EventBus` struct with a serial `run(shutdown: CancellationToken)` dispatcher loop that fans a single bounded-mpsc input out to kind-specific handlers (with an `on_any` fallback), `Handler` / `HandlerKey` trait placeholders, and `panic::catch_unwind` isolation so a faulting handler does not kill the loop. Added `BlockError::Bus(String)` variant for bus-local errors.
- EventBus handler Isle split (Subtask 2 of 4) — `bus.on(kind, fn)` / `bus.on_any(fn)` dump the Lua handler to bytecode via `Function::dump(true)` and reload it on a dedicated FullAsync Isle worker thread (`handler_isle`). The main VM keeps only a thin dispatcher that forwards `Event` to the Isle via channel. Rationale: CPU-bound Lua handlers (tight loops that do not `yield`) previously occupied the main-thread `LocalSet`, which blocked the `AGENT_BLOCK_TASK_GRACE_MS` shutdown waker. The Isle split unblocks the main thread; see also Subtask 3 below for the end-to-end grace guarantee.
- EventBus handler grace-bounded shutdown (Subtask 3 of 4) — `LuaHandler::call` now spawns via `AsyncIsle::spawn_coroutine_call` and holds a `CancelOnDrop` guard over the returned `AsyncTask`. When the grace timeout drops the dispatcher future, the guard fires `CancelToken::cancel()`; in `mlua-isle` 0.4.1 this races the coroutine future against `cancel.cancelled()` inside a biased `tokio::select!`, dropping the AsyncThread future and cascading to any awaited Rust resource (e.g. `tokio::process::Child` from `sh.exec`). `__bus_dispatch` rewritten as pure Lua (`lua.load(src).eval()`) using `std.json` for payload / meta codec, so user handlers that `coroutine.yield` (through `sh.exec`, `task.sleep`, `mesh.request`, etc.) propagate through Lua frames instead of crashing with "attempt to yield across a C-call boundary". Stress matrix on real mesh (`wss://agent-mesh.fly.dev/relay/ws`) — 3 handler shapes (CPU-bound `bus.on`, CPU-bound `bus.on_any`, `sh.exec sleep 60`) × 4 grace values (500/1000/2000/5000 ms) × 2 iterations = **24/24 PASS**, elapsed scales linearly with grace (e.g. g=1000 → 1249/1160 ms, g=5000 → 5212/5290 ms).
- Handler registration rejects non-Lua closures (C functions / Rust closures wrapped via `create_function`) with a clear `bus.on: handler must be a pure Lua function` error, because `Function::dump` only supports Lua bytecode.
- Upvalue semantics: upvalues captured by the handler closure must be serialisable to Lua bytecode — primitives / tables of primitives work, but `userdata` / `thread` / C-function upvalues fail at `dump` time. Doc comments on `bus.on` / `bus.on_any` / the `src/bridge/bus.rs` module header document the full contract.
- `examples/bus-handler-grace/` runnable example (handler.lua + verify.sh + README) and `docs/runbooks/e2e-bus-handler.md` step-by-step runbook exercise the grace window end-to-end against the public mesh relay. The runbook pattern follows NATS-by-Example (runnable) + etcd/K8s runbook (prose) conventions for AI/Agent-reproducible E2E.
- `examples/bus-handler-fast/` regression example on the non-pathological fast path.

### Changed

- `mlua-isle` dep bumped from `0.4` to `0.4.1` for the `select!`-based cancel in `execute_coroutine_{eval,call}`. Without this upstream change, a handler suspended in `.await` (rather than executing Lua bytecode) could not be preempted via the debug hook alone.

### Fixed

- **Grace window honoured end-to-end.** Subtask 2 alone (Isle split) did not bound process exit under `AGENT_BLOCK_TASK_GRACE_MS`: the main thread was unblocked as intended, but the handler Isle worker thread kept running the Lua handler to completion — `run_with_grace` emitted the `grace window exceeded; forcing exit` warn at +grace, yet the process kept the Isle alive until the Lua handler finished. Pre-fix real-mesh single-shot measurement: grace=1000ms, 60 s CPU-bound handler → elapsed **59 567 ms**. Subtask 3 (cancel-on-drop + upstream `mlua-isle` 0.4.1 `select!`) fixes this; post-fix stress matrix passes 24/24 with elapsed scaling linearly with grace.

### Deferred

- Subtask 4 acceptance tests (formal pass/fail matrix for grace / overwrite / on_any precedence) remain deferred to a follow-up release.

## [0.5.1] - 2026-04-17

### Changed

- `std.task` / `std.sql` / `std.kv` Lua bridge implementation moved upstream to `mlua-batteries` 0.3 (`task` / `sql` / `kv` features). The `bridge/task` / `bridge/sql` / `bridge/kv` modules become thin adapters that translate `AGENT_BLOCK_TASK_DRIVER` / `AGENT_BLOCK_TASK_GRACE_MS` / `AGENT_BLOCK_SQL_*` env vars into `mlua_batteries::task::TaskConfig` / `mlua_batteries::sql::SqlConfig` and delegate to `register_with`. Lua tool helpers (`sql_tools.lua` / `kv_tools.lua`) stay host-side because they require the `tool` global. No behavioural change: all 35 e2e tests pass unchanged. Net diff: −1656 lines.

## [0.5.0] - 2026-04-16

### Added

- `std.task` Lua bridge — structured concurrency primitives on `tokio::task::LocalSet`. Public API: `task.spawn(fn, opts?) -> handle`, `task.scope(name?, fn)`, `task.with_timeout(ms, fn, opts?)`, `task.sleep(ms)`, `task.yield()`, `task.checkpoint()`, `task.cancelled()`, `task.current()`. `handle:join()` / `handle:cancel()` / `scope:spawn()` / `scope:cancel()` surface per-task and per-scope control. Child tasks inherit a `CancelToken` via `tokio::task_local!`, so a parent cancel propagates cooperatively to every descendant at the next suspension point.
- `task.with_timeout` 3-stage graceful-abort teardown (Kubernetes / ASP.NET Core / Spring Boot pattern): (1) `token.cancel()` on deadline, (2) `drain_scope` under `timeout(grace_ms)`, (3) `AbortHandle` hard-abort for any child that did not reach a checkpoint. `tracing` events at `target = "task"` trace each stage (`debug` on cancel / normal drain, `warn` on grace expiry with remaining child count).
- Per-call grace override via `opts.grace_ms` and VM-wide override via `AGENT_BLOCK_TASK_GRACE_MS` env var. Default grace is 1 s — long enough for local cleanup (DB flush, fsync, HTTP release), short enough not to mask real hangs.
- Cancel-aware sleep and yield: `task.sleep` / `task.yield` / `task.checkpoint` all observe the enclosing `CancelToken`, so `pcall`-swallowed cancellations reappear at the next checkpoint and cannot be silently suppressed.
- Optional `coroutine` driver (`opts.driver = "coroutine"` or `AGENT_BLOCK_TASK_DRIVER=coroutine`): drives the user function via `Thread::resume` rather than `Function::call_async`, enabling `coroutine.yield(ms)` as a cancel-aware sleep inside a raw Lua thread.

#### Limits and silent behaviour

- **Per-scope child cap**: `scope:spawn` rejects beyond 32 concurrent children. Long fan-outs must batch or use a worker-pool pattern.
- **Dropped-handle error suppression**: if a `task.spawn` `handle` is dropped without `handle:join()`, the child's error is recorded via `tracing::error` but is **not** propagated into the surrounding scope body (first-error / `Task.WhenAll` semantics; no `ExceptionGroup`). To surface child errors, keep and join the handle.
- **ENV parse is silent**: a malformed `AGENT_BLOCK_TASK_GRACE_MS` (non-numeric, negative, overflow) falls back to the built-in default without raising — a bad shell env must not break every `with_timeout` in the VM at call time. Same policy as `AGENT_BLOCK_TASK_DRIVER`.

### Changed

- `std.sql` / `std.kv` now observe the enclosing task's `CancelToken` in `race_timeout` and call `sqlite3_interrupt` as soon as the task scope cancels. Before this change, `task.with_timeout` wrapping a long SQL query had to wait for the per-call `AGENT_BLOCK_SQL_QUERY_TIMEOUT_MS` to expire; task-driven cancel did not reach the blocking pool. This integration is the primary rationale for building `std.task` — SQL/KV are now task-API-native. The wall-clock `timeout` remains as a safeguard when called outside any task scope (`effective_token()` returns `None`).

#### Usage note — `task.scope` is cooperative-only

`task.scope` has no deadline and performs no hard abort; on the error path it issues `token.cancel()` and awaits `drain_scope` until every child exits. This follows Trio / Swift `withThrowingTaskGroup` / Kotlin `coroutineScope` / Rust `moro` / `tokio-util::TaskTracker`. Consequence: **a child that never reaches a checkpoint (e.g. `while true do end`, blocking FFI without `task.checkpoint()`) will deadlock `task.scope`.** Mitigation:

- Wrap untrusted / CPU-bound work with `task.with_timeout(ms, fn, { grace_ms = … })` — `with_timeout` is the only primitive that hard-aborts, and only after the grace window.
- Insert `task.checkpoint()` (or `task.yield()` / cancel-aware `task.sleep`) in long-running loops so the child can observe cancellation.

## [0.4.1] - 2026-04-16

### Changed

- `agent-mesh-core` / `agent-mesh-sdk` 0.3.0 → 0.3.1 via `cargo update` (upstream patch release).

## [0.4.0] - 2026-04-15

### Added

- `std.kv` Lua bridge (embedded, agent-private persistent KVS). Async API `std.kv.get/set/delete/list(ns, key?)` backed by SQLite (`__kv` table, `WITHOUT ROWID`). Namespace validated (`^[a-zA-Z0-9_\-]+$`). Shares the bridge's `spawn_blocking` + query-timeout + `sqlite3_interrupt` infrastructure with `std.sql`.
- `std.sql` Lua bridge (embedded, agent-private SQLite with WAL). Async API `std.sql.query(sql, params?) -> rows` / `std.sql.exec(sql, params?) -> { affected, last_id }`. Runs inside `tokio::task::spawn_blocking`; lock acquisition happens inside the blocking task to avoid `await`-holding-lock. Query timeout via `tokio::time::timeout` races against an `InterruptHandle` so runaway queries free the Mutex promptly.
- `std.sql.null` sentinel (`mlua::Value::NULL` = `LightUserData(null_ptr)`) exported for SQL-NULL round-trip on the Lua side. NULL columns arrive as the sentinel instead of being silently skipped, preserving the distinction between "column is NULL" and "column absent". The global `json_to_lua` also emits this sentinel for `serde_json::Value::Null`, so `kv` / `sql` / `mcp` / `llm` bridges all agree.
- `std.kv.register_tools(opts?)` and `std.sql.register_tools(opts?)` — LLM-facing tool registration helpers. Accept `{ allowed, prefix }` and register prefixed tools (`kv_get` / `kv_set` / …, `sql_query` / `sql_exec`) via `tool.register`. Return array of registered tool names.
- `tool.call(name, input)` is now async; handlers declared with `tool.register` may be async functions (Lua 5.4 coroutine boundary handled by mlua-isle). Sequential execution guaranteed via `RefCell` borrow check in the bridge.
- ENV-driven config for bridges:
  - `AGENT_BLOCK_HOME` — base dir for all on-disk state (default `~/.agent-block`).
  - `AGENT_BLOCK_KV_PATH` — override KV SQLite path (default `{base}/kv.sqlite`).
  - `AGENT_BLOCK_SQL_PATH` — override SQL SQLite path (default `{base}/db.sqlite`).
  - `AGENT_BLOCK_SQL_BUSY_TIMEOUT_MS`, `AGENT_BLOCK_SQL_QUERY_TIMEOUT_MS`, `AGENT_BLOCK_SQL_JOURNAL_MODE` — SQLite tuning.
  - `:memory:` paths short-circuit journal/PRAGMA setup for tests.
- E2E fixtures and tests: `tests/fixtures/sql_roundtrip.lua`, `tests/fixtures/sql_null.lua`, `tests/e2e_sql.rs` (NULL-sentinel round-trip), plus `examples/agent_with_sql.lua` demonstrating the LLM agent using `sql_query` / `sql_exec` tools.

### Changed

- `std.kv` internal storage migrated from JSON-file-per-namespace (`{base}/kv/{ns}.json`, whole-namespace rewrite on every mutation, no `fsync(parent_dir)`) to a single SQLite table on a dedicated `kv.sqlite` file. Eliminates the cross-process lost-update window and the full-rewrite cost. Lua API is unchanged; legacy `{base}/kv/*.json` data is **not** migrated and should be deleted.
- SQL param conversion rejects non-finite `f64` (NaN / ±Inf) with an indexed error. `run_query` on `ValueRef::Real` also errors on non-finite instead of silently lowering to NULL — serde_json cannot represent them and the prior path corrupted the round-trip.
- `e2e_agent` tests isolated via per-test `tempdir()` + `AGENT_BLOCK_HOME` env to prevent WAL init races on shared `~/.agent-block` paths under parallel `cargo test`.

### Security

- `rustls-webpki` 0.103.10 → 0.103.12 via `cargo update`. Fixes RUSTSEC-2026-0098 (name constraints wrongly accepted for URI names) and RUSTSEC-2026-0099 (wildcard certificate name constraints wrongly accepted).
- `rand` 0.9.2 → 0.9.4 via `cargo update`. Clears RUSTSEC-2026-0097 (unsound with a custom logger using `rand::rng()`) on that version. `rand` 0.8.5 remains via `agent-mesh-core 0.3` and is tracked as an allowed advisory warning pending an upstream bump.

## [0.3.0] - 2026-04-15

### Added

- `blocks/` StdPkg system: Lua modules embedded via `include_str!` are bundled into the binary and loadable with `require()`. File-system copies in `project_root/blocks/` or `exe_dir/blocks/` take precedence (hot-reload friendly). No path configuration required after `cargo install`.
- Generic Agent module (`require("agent")`): ReAct loop with MCP tool integration and dual budget control (`max_iterations` + `max_tokens_budget`). Connects to MCP servers, merges their tool schemas with registered Lua tools, dispatches `tool_use` responses, and returns a structured result `{ ok, content, usage, num_turns, error, messages }`.
- E2E tests and sample script for the agent module (`tests/e2e_agent.rs`, `tests/fixtures/agent_require.lua`, `examples/test_agent.lua`).
- `--mcp-timeout-secs` CLI flag for per-RPC MCP timeout, applied uniformly to `connect` / `list_tools` / `call_tool` / `disconnect`.
- `tracing::warn!` on every MCP error path (spawn / initialize / list_tools / call_tool / disconnect — timeout and protocol failures alike) so autonomous runs leave a Rust-side log trail in addition to the Lua-visible error. Structured fields include `server`, `tool`, `timeout`, `error`.
- E2E regression tests for the "autonomous-agent visibility" contract: CLI must reject `--mcp-timeout-secs 0` at parse time; MCP timeouts and unknown-server errors must propagate to Lua AND emit `tracing::warn!` (`tests/e2e_mcp.rs`, `tests/fixtures/mcp_errors.lua`).

### Changed

- MCP client (`src/mcp_client.rs`) migrated from a bespoke JSON-RPC stdio implementation to [rmcp](https://crates.io/crates/rmcp) 1.4.x. The `McpServer` struct and hand-rolled request/response loop are replaced by `RunningService<RoleClient, ()>` from rmcp. The `()` unit type provides the default `ClientHandler`, which returns `method_not_found` for `sampling/createMessage` (Sampling API not advertised).
- `McpManager::call_tool` replaces the generic `call(method, params)` method. The Lua-visible API (`mcp.connect`, `mcp.list_tools`, `mcp.call`, `mcp.disconnect`) is unchanged.
- `mcp.list_tools` now uses `list_all_tools()` internally, which handles cursor-based pagination automatically.
- `mcp.call` and `mcp.list_tools` now return rmcp typed results serialised via `serde_json::to_value`, preserving the existing Lua JSON shape (`tools[].name`, `tools[].inputSchema`, `content[].type`, `content[].text`).
- `mcp.call` return table now includes `is_error` (mirrors MCP `isError`) and optional `structured_content` (mirrors MCP `structuredContent`). `ok` remains reserved for transport / protocol / timeout failures; tool-execution errors are passed through so the LLM can self-correct, matching the MCP 2025-06-18 spec intent. `blocks/agent` ReAct loop now forwards `is_error` to the Anthropic `tool_result` block.
- `McpManager::call_tool` now validates that `arguments` is a JSON object (or `Null` for "no arguments") up-front; arrays/scalars are rejected with a clear error rather than being silently dropped.
- `McpManager::disconnect` now reuses the configured `rpc_timeout` for the cancel round-trip (removed the separately hardcoded 5s `CANCEL_TIMEOUT`). `disconnect_all` logs 2nd-and-later errors at `warn` level instead of discarding them silently.
- `mcp.connect` argv iteration now uses integer indices (`1..=len`) instead of `pairs`, guaranteeing argument order regardless of Lua table layout.
- Internal manager concurrency primitive switched from `tokio::sync::Mutex<McpManager>` to `tokio::sync::RwLock<McpManager>`. `list_tools` / `call_tool` take `&self` so concurrent RPCs — including against the same server — proceed in parallel under read guards; `connect` / `disconnect` take the write guard. Per-server request multiplexing is delegated to rmcp's `Peer`. Covered by in-process concurrency tests.
- **Breaking (Rust API)**: `McpManager::with_rpc_timeout` now returns `BlockResult<Self>` and rejects `Duration::ZERO`. A zero timeout would silently turn every `tokio::time::timeout` into an immediate error; for an autonomous agent that "everything broken" mode must surface at construction, not at the first RPC. The CLI flag is additionally range-checked by clap (`value_parser!(u64).range(1..)`) so the misconfig fails at parse time. The Lua-visible API is unchanged.

## [0.2.0] - 2026-04-10

### Added

- `llm.*` bridge: `llm.extract_json(text)`, `llm.strip_fences(text)` via llm-extract
- `.env` file loading via dotenvy for API key management
- `.env.example` template for quick setup

### Changed

- Moved sample scripts from `scripts/` to `examples/`

## [0.1.0] - 2026-04-10

### Added

- Lua-first async agent runtime built on mlua-isle
- Bridge modules: HTTP, MCP, Mesh, Tool, Shell, Log
- MCP client manager for connecting to external MCP servers
- AgentMesh integration for inter-agent communication
- CLI interface with `clap` for script execution
- Dual license: MIT OR Apache-2.0
