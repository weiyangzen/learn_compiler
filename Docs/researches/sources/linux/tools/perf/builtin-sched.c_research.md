# Research: sources/linux/tools/perf/builtin-sched.c

## Purpose

`builtin-sched.c` implements the `perf sched` command family for analyzing Linux scheduler traces. It covers trace recording (`record`), latency aggregation (`latency`), CPU timeline visualization (`map`), workload replay (`replay`), timestamped scheduling history (`timehist`), and scheduler-stat collection/reporting (`stats`). The file is a command-level integration layer: it configures `perf_tool` callbacks, reads `perf.data` sessions, interprets scheduler tracepoint payloads, and prints mode-specific reports.

## Important APIs and Data Structures

- `struct perf_sched` is the command state. It owns the embedded `struct perf_tool`, mode handler table, sort state, current per-CPU PID/thread tracking, replay counters, latency trees, map options, timehist options, and optional `perf_session`/`perf_data` handles used by schedstat recording.
- `struct trace_sched_handler` is the internal dispatch table used by `latency`, `map`, and `replay`. Generic tracepoint callbacks parse perf samples and then call mode-specific `switch_event`, `runtime_event`, `wakeup_event`, `fork_event`, and `migrate_task_event` handlers.
- Replay uses `struct task_desc` and `struct sched_atom` to reconstruct per-task run, sleep, and wakeup atoms. Worker pthreads and semaphores replay those atoms while measuring runtime.
- Latency reporting uses `struct work_atom` and `struct work_atoms`. These are grouped in cached red-black trees, track sleep/runnable/scheduled-in state, accumulate runtime and wakeup-to-schedule latency, and support sorting by PID, average latency, max latency, switch count, or runtime.
- Timehist uses `struct thread_runtime`, `struct evsel_runtime`, and `struct idle_thread_runtime` as per-thread, per-event-selector, and per-idle-CPU runtime state. It tracks run time, wait categories, wakeup delay, pre-migration delay, priority, callchains, and idle histories.
- Map mode uses `struct perf_sched_map` for compact CPU display, task-name filters, fuzzy matching, CPU filters, and highlighting selected PIDs or CPUs.
- Schedstat mode uses `struct schedstat_cpu` and `struct schedstat_domain` lists around synthesized `PERF_RECORD_SCHEDSTAT_CPU` and `PERF_RECORD_SCHEDSTAT_DOMAIN` records. Version-specific schedstat fields are expanded through `perf/schedstat-v15.h`, `perf/schedstat-v16.h`, and `perf/schedstat-v17.h` macro includes.

## Control Flow

- `cmd_sched()` initializes a `struct perf_sched`, defines shared and subcommand-specific options, installs mode dispatch tables, parses the subcommand, and routes to the selected mode.
- `record` is implemented by `__cmd_record()`, which builds a `perf record` argv including scheduler tracepoints such as `sched_switch`, `sched_stat_runtime`, `sched_process_fork`, `sched_wakeup_new`, `sched_migrate_task`, and either `sched_waking` or `sched_wakeup`. It conditionally adds schedstat tracepoints only when exposed.
- `latency`, `map`, and `replay` all call `perf_sched__read_events()`. That function creates a read-mode `perf_session`, initializes symbols, prefers `sched_waking` over `sched_wakeup` when present, assigns tracepoint handlers, processes ordered events, and records lost-event statistics.
- Generic event callbacks (`process_sched_switch_event`, `process_sched_runtime_event`, `process_sched_wakeup_event`, `process_sched_migrate_task_event`, `perf_sched__process_fork_event`) parse tracepoint fields and forward to the active `trace_sched_handler`.
- `perf_sched__lat()` sets up per-CPU switch timestamps, reads events, merges per-PID or per-comm latency data, sorts the resulting work atoms, prints the latency table, reports bad events, and frees the sorted atom tree.
- `perf_sched__map()` allocates current-thread arrays, prepares CPU and color filters, reads switch events, and prints visual CPU timeline rows from `map_switch_event()`.
- `perf_sched__replay()` calibrates run/sleep overhead, reads events into replay atoms, creates replay worker threads, repeatedly runs the reconstructed workload, prints timing statistics, and tears down threads and mutexes.
- `perf_sched__timehist()` builds a specialized `perf_tool` setup, validates sample attributes, installs timehist handlers, requires `sched_switch`, optionally installs migration handling, processes events, and optionally prints a summary.
- `perf_sched__schedstat_record()`, `perf_sched__schedstat_report()`, `perf_sched__schedstat_diff()`, and `perf_sched__schedstat_live()` synthesize/read schedstat records, optionally enable `/proc/sys/kernel/sched_schedstats`, build before/after diffs, and render CPU/domain tables.

## Dependencies

The file depends heavily on perf utility layers: `util/session.h`, `util/tool.h`, `util/evlist.h`, `util/evsel.h`, `util/thread.h`, `util/cpumap.h`, `util/thread_map.h`, `util/symbol.h`, `util/callchain.h`, `util/time-utils.h`, `util/synthetic-events.h`, `util/trace-event.h`, and `util/stat.h`. It also uses subcommand parsing and pager helpers from `subcmd`, libtraceevent tracepoint metadata through perf wrappers, pthreads/semaphores for replay, procfs helpers for schedstat control, and Linux/perf headers for CPU maps, error helpers, time constants, and schedstat version definitions.

## Integration Points

- Exports `cmd_sched()` as the builtin entry point used by perf's command dispatcher.
- Calls `cmd_record()` for `perf sched record`, and aliases `perf sched script` directly to `cmd_script()`.
- Consumes perf sessions through `perf_session__new()`, `perf_session__set_tracepoints_handlers()`, and `perf_session__process_events()`.
- Relies on tracepoint field names such as `prev_pid`, `next_pid`, `prev_state`, `pid`, `runtime`, `comm`, `prev_comm`, and `next_comm`; schema drift in scheduler tracepoints directly affects parsing.
- Uses machine/thread APIs to resolve and retain `struct thread` objects, and uses thread private storage for timehist and map runtime metadata.
- Schedstat record/live modes synthesize perf records with `perf_event__synthesize_schedstat()` and consume CPU-domain metadata from perf headers or `build_cpu_domain_map()`.

## Risks

- Several paths assume valid CPU indexes and use fixed `MAX_CPUS` arrays; unexpected sample CPU values can be ignored in replay or trigger `BUG_ON()` in latency/timehist paths.
- Latency accuracy depends on complete scheduler tracepoint coverage. CPU filtering, lost events, or missing wakeup events can leave tasks in inferred states and produce corrected or incomplete latency results.
- `sched_waking` is preferred when available and causes `sched_wakeup` to be ignored; mixed recordings need that preference to match user expectations.
- Replay is inherently approximate because it reconstructs scheduling behavior with userspace threads, semaphores, busy waits, and sleep calibration rather than kernel scheduling internals.
- Schedstat handling has global list state (`cpu_head`, second-pass pointers, `after_workload_flag`) that must be reset between report/diff/live runs; failures in the middle can leave partial state until cleanup.
- Schedstat field handling is version-gated to versions 15, 16, and 17, so unsupported kernel schedstat formats may silently omit field expansion.
- Enabling/disabling `/proc/sys/kernel/sched_schedstats` requires permissions and must restore the prior state only when this command changed it.

## Test and Build Signals

- Build signal: this file should compile as part of `tools/perf`, with optional behavior depending on tracepoint availability and schedstat version headers.
- Runtime smoke tests should cover `perf sched record`, then `perf sched latency`, `perf sched map`, `perf sched timehist`, and `perf sched replay` against the resulting `perf.data`.
- Timehist-specific signals include successful rejection when no `sched_switch` event exists, correct handling of `--cpu`, `--time`, `--summary`, `--wakeups`, `--migrations`, `--show-prio`, and callchain options.
- Schedstat signals include `perf sched stats record`, `report`, `diff`, and live reporting with and without `--cpu`; permission failures opening `/proc/sys/kernel/sched_schedstats` should produce clean errors.
- Negative-data signals include lost events, unordered timestamps, invalid priority strings, invalid CPU lists, missing schedstat data, and mismatched CPU/domain topology during diff.
