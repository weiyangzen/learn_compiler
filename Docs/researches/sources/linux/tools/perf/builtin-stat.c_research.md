# Research: sources/linux/tools/perf/builtin-stat.c

## Purpose

`builtin-stat.c` implements the `perf stat` builtin and its `record`/`report` subcommands. It measures performance counter totals for a workload, an existing task/thread, selected CPUs, cgroups, BPF programs, or system-wide targets; prints interval/final summaries; and can serialize stat records into `perf.data` for later replay by `perf stat report`.

The file owns command-line option parsing, default metric/event selection, counter opening and fallback, workload launch, interval polling/control-fd handling, aggregation setup, BPF/tool counter reads, output formatting delegation, and cleanup of mode-specific state such as SMI freeze and I/O stat helpers.

## Important APIs/Data Structures

- `cmd_stat()` is the builtin entry. It creates the evlist, parses options and subcommands, validates target/aggregation combinations, expands metrics/cgroups/default events, builds maps, allocates stat storage, runs repeated measurements, prints final output, and tears everything down.
- `struct perf_stat` stores stat-record/report state: `struct perf_data`, `struct perf_session`, embedded `struct perf_tool`, requested CPU/thread maps, aggregation mode/level, byte accounting, and map-allocation state.
- `struct opt_aggr_mode` captures mutually overriding command-line aggregation choices before `opt_aggr_mode_to_aggr_mode()` converts them to `enum aggr_mode`.
- Global command state includes `evsel_list`, `target`, `stat_config`, `all_counters_use_bpf`, `child_pid`, `ref_time`, interval/repeat flags, output controls, metric strings, and `struct rusage_stats` for fallback user/system time counters.
- Counter read paths are split across `read_bpf_map_counters()`, `read_counters_with_affinity()`, `read_tool_counters()`, `read_counter_cpu()`, and `read_single_counter()`.
- Runtime execution is handled by `run_perf_stat()` and `__run_perf_stat()`, with `dispatch_events()` polling child/target/control fds and `process_interval()` producing periodic snapshots.
- Aggregation setup is handled by `perf_stat_init_aggr_mode()` for live measurements and `perf_stat_init_aggr_mode_file()` for report mode, using `aggr_cpu_id` helpers for socket, die, cluster, cache, core, node, CPU, global, and thread modes.
- `__cmd_record()` configures stat recording, while `__cmd_report()` reads stat records from a perf session and replays them through `process_stat_config_event()`, stat map callbacks, and `process_stat_round_event()`.

## Control Flow

`cmd_stat()` initializes locale, creates `evsel_list`, installs option flags for non-negatable parser callbacks, and parses either normal `perf stat`, `perf stat record`, or `perf stat report`. Normal mode converts aggregation options, configures CSV/JSON/output handling, validates incompatible options, validates the target, and may make system-wide collection the default when no explicit target is present.

Metric and event setup happens after target information is known. User-specified metrics are parsed with `metricgroup__parse_groups()`. `add_default_events()` then handles transaction, SMI, topdown, detailed, and default metric groups, including default metric ordering and skippability. Cgroup expansion, BPF counter CPU requirements, map creation, CPU-map consistency checks, thread comm loading, NUMA setup, interval/timeout validation, aggregation maps, and stat storage allocation follow.

For each repeat run, `run_perf_stat()` optionally executes pre/post commands and calls `__run_perf_stat()`. `__run_perf_stat()` prepares a child workload when a command is present, loads BPF counters, opens perf events CPU-by-CPU, handles unsupported/fallback/weak-group errors, stores event IDs for recording, writes record headers and stat config records, enables counters, starts the workload, and dispatches interval/control/poll events until the workload, timeout, target, or signal ends.

After collection, counters are disabled before group leaders are closed, wall time and rusage stats are updated, all counter classes are read, and `process_counters()` feeds `perf_stat_process_counter()`, merged-counter processing, and per-core processing. Non-record mode closes the evlist immediately after final reads; record mode keeps it alive until final stat-round records and headers are written.

Interval mode repeatedly calls `process_interval()`, which reads counters, processes them, optionally emits a `PERF_STAT_ROUND_TYPE__INTERVAL` record, updates interval wall time, and delegates printing to `evlist__print_counters()`. Summary mode suppresses final reads until the summary pass.

`perf stat report` opens a read session, installs `perf_tool` callbacks for attrs, maps, stat config, stat values, and stat rounds, reconstructs CPU/thread maps, initializes aggregation from either pipe state or file header topology, processes the session, and prints counters at each round/final marker.

## Dependencies

This file depends on perf's event, session, stat, metric, and target layers: `util/evlist.h`, `util/evsel.h`, `util/parse-events.h`, `util/stat.h`, `util/metricgroup.h`, `util/session.h`, `util/header.h`, `util/event.h`, `util/synthetic-events.h`, `util/target.h`, `util/cpumap.h`, `util/thread_map.h`, `util/counts.h`, and `util/topdown.h`.

It also integrates optional or platform-specific helpers for cgroups, BPF counters, libpfm parsing, I/O stat metrics, Intel TPEBS, tool PMU counters, CPU cache topology, affinity optimization, procfs/sysfs access, signals, wait/rusage collection, locale formatting, and Linux perf event data structures.

## Integration Points

`cmd_stat()` is exported to perf's builtin dispatcher. In record mode it writes stat-specific perf records consumed by this same file's report mode through `perf_session__process_events()`.

The evlist contract is central. Events are parsed or generated here, then configured with counting attributes, opened through `evsel__open_per_cpu_and_thread()`, enabled/disabled through `evlist__enable()` and `evlist__disable()`, read through `evsel__read_counter()` or BPF/tool-specific helpers, and finally printed by stat utility code.

Metric integration flows through `metricgroup__parse_groups()`, default metric group names, topdown metric discovery, SMI metric discovery, and copied metric-event metadata. Output integration is delegated to `evlist__print_counters()` and `stat_config.output`, so formatting behavior is shared with other stat utilities.

Target integration uses `struct target` and map creation to bridge command options such as `-p`, `-t`, `-a`, `-C`, cgroups, BPF programs, enable-on-exec workloads, and system-wide fallback. Control-fd integration allows external enable/disable commands to force interval snapshots before state changes.

## Risks

- Counter opening is highly mode-sensitive. Unsupported events, fallback events, weak groups, BPF counters, tool counters, per-thread maps, and affinity iteration all have different retry and read semantics.
- Aggregation IDs must match the data source. Live mode reads topology from local CPU helpers, while report mode reconstructs IDs from `perf_env`; cache aggregation depends on sysfs/header cache maps and user-selected cache level.
- Signal and child-lifecycle handling is race-sensitive. `skip_signal()` deliberately clears `child_pid`, and `sig_atexit()` blocks `SIGCHLD` before killing a remaining child to avoid PID reuse accidents.
- Interval, timeout, repeat, forever, record, and summary modes share state in `stat_config`. Small changes can cause double reads, missing final reads, or inconsistent wall-time statistics.
- `perf stat record` must preserve enough IDs, maps, stat config, and stat-round markers for old and new report readers; pipe mode has different header behavior than regular files.
- SMI cost mode writes `freeze_on_smi` and must restore it on cleanup when this command changed it.
- Output options interact: CSV disables big-number formatting, metric-only is incompatible with repeat/per-thread, JSON metric-only disables threshold computation, and interval-clear requires a TTY.

## Test/Build Signals

Build coverage should include baseline tools plus optional `HAVE_BPF_SKEL`, `HAVE_LIBPFM`, and x86 TPEBS support. Both enabled and disabled optional builds matter because option tables and counter paths are conditional.

Runtime smoke tests should cover `perf stat true`, `perf stat -a -- sleep 1`, `perf stat -e cycles,instructions -- <workload>`, interval mode with `-I`, repeat mode with `-r`, CPU selection with `-C`, per-thread aggregation, cgroup expansion, metric groups with `-M`, topdown, and CSV/JSON output.

Record/report checks should run `perf stat record -- <workload>` followed by `perf stat report -i perf.data`, including interval records and non-default aggregation modes. Negative tests should verify unsupported events are skipped or rejected correctly, weak groups are retried outside the group, `--timeout` rejects interval mode, `--metric-only` rejects repeat/per-thread, and `--cgroup`/`--for-each-cgroup` conflicts are reported cleanly.
