# Research: sources/linux/tools/perf/builtin-lock.c

## Purpose

`builtin-lock.c` implements `perf lock`, including trace recording, classic lock reports, lock metadata dumps, script aliasing, and lock contention reporting. It consumes lock tracepoints from perf.data or uses BPF collection for live contention statistics when built with BPF skeleton support.

## Important APIs and Data Structures

- `cmd_lock()` is the builtin entry point and dispatches `record`, `report`, `script`, `info`, and `contention`.
- `struct thread_stat` tracks per-thread lock sequence state in an RB tree.
- `struct lock_seq_stat` records the state machine for a lock address in one thread, including previous event time and read-lock nesting.
- `struct lock_stat` stores aggregated lock counters, wait-time totals/min/max/average, names, flags, callstacks, and broken-sequence markers. It is stored in `lockhash_table`.
- `struct lock_key` describes sortable/printable report columns such as acquired, contended, total wait, max wait, min wait, and average wait.
- `struct trace_lock_handler` selects which tracepoint handlers are active for report or contention mode.
- `struct lock_filter`, `struct lock_delay`, and `struct lock_contention` integrate filtering, injected delays, aggregation mode, BPF maps, and result storage.

## Control Flow

`cmd_lock()` allocates the lock hash table, parses common options, and dispatches. `record` validates available lock tracepoints, falls back from lockstat tracepoints to contention tracepoints when needed, builds a `perf record` command, and invokes `cmd_record()`.

Classic `report` and `info` call `__cmd_report()`. This opens a perf session, registers handlers for lock and contention tracepoints, sets output columns and sort key, processes samples, and either dumps thread/map information or sorts and prints lock statistics. Lockdep-style handlers (`report_lock_acquire_event()`, `report_lock_acquired_event()`, `report_lock_contended_event()`, `report_lock_release_event()`) drive a per-thread state machine and update counters/timing.

`contention` mode calls `__cmd_contention()`. It validates incompatible options, chooses aggregation by caller, task, address, or cgroup, initializes a perf session or BPF tracing context, applies filters, collects events, sorts results, and prints stdio or CSV output. Non-BPF contention consumes `lock:contention_begin` and `lock:contention_end`; BPF mode prepares an evlist/target, starts tracing, waits for a signal, reads maps, and prints results.

Output is driven by selected `lock_key` objects. Report mode prints a compact name-first table; contention mode prints columns plus an aggregation-specific identity such as caller, pid/comm, address/symbol/type, or cgroup.

## Dependencies

The file depends on perf sessions, tools, evsels, evlists, symbols, maps, threads, callchains, cgroups, targets, and tracepoint helpers. Lock-specific helpers come from `util/lock-contention.h` and BPF data definitions from `util/bpf_skel/lock_data.h`. It also relies on kernel tracepoints such as `lock:lock_acquire`, `lock:lock_acquired`, `lock:lock_contended`, `lock:lock_release`, `lock:contention_begin`, and `lock:contention_end`.

## Integration Points

- Registers tracepoint handlers through `perf_session__set_tracepoints_handlers()` and `event_update` handling so dynamic evsel updates receive handlers.
- Reuses `cmd_record()` and `cmd_script()` for subcommand behavior.
- Uses symbol and callchain APIs to resolve contention callers, kernel lock symbols, and optional callstack filters.
- Integrates cgroup filtering through `cgroup__new()` and `read_cgroup_id()`.
- Integrates BPF collection through `lock_contention_prepare()`, `lock_contention_start()`, `lock_contention_read()`, and `lock_contention_finish()`.

## Risks

- The lock state machine is sensitive to dropped or reordered tracepoints; broken sequences are counted but can reduce accuracy.
- Many options mutate global static state, so repeated in-process invocations need careful cleanup.
- Filtering by symbols requires deferred kernel symbol resolution and can silently ignore unknown symbols with warnings.
- CSV separators cannot include characters used by type flags, symbol offsets, or symbol names; validation catches common conflicts.
- BPF-only options such as owner/cgroup reporting are guarded, but behavior diverges significantly between BPF and perf.data modes.

## Test/Build Signals

Build coverage should include configurations with and without BPF skeleton support and kernels with or without `CONFIG_LOCKDEP`/`CONFIG_LOCK_STAT` tracepoints. Runtime checks should cover `perf lock record`, `report`, `info --threads --map`, `script`, and `contention` in both perf.data and BPF modes where available. Important option tests include custom sort/field lists, `--combine-locks`, `--threads`, `--lock-addr`, lock type/address/callstack/cgroup filters, CSV output, owner reporting, max stack validation, and injected delay parsing.
