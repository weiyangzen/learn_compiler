# Research: sources/linux/tools/perf/builtin-ftrace.c

## Purpose

`builtin-ftrace.c` implements `perf ftrace`, a wrapper around the kernel ftrace filesystem. It supports live trace streaming, function latency histograms, and function duration profiling while reusing perf target parsing and workload launching.

## Important APIs and Data Structures

- `struct perf_ftrace` is populated in `cmd_ftrace()` and carries target selection, tracer options, filter lists, graph options, latency histogram settings, event pairs, and profile state.
- `tracing_instance` names a per-run tracing instance under `tracing/instances/perf-ftrace-XXXXXX`.
- File helpers `get_tracing_instance_file()`, `write_tracing_file()`, `append_tracing_file()`, and `read_tracing_file_to_stdout()` abstract writes and reads to tracefs instance files.
- Setup helpers include `reset_tracing_files()`, `set_tracing_options()`, `set_tracing_pid()`, `set_tracing_cpu()`, `set_tracing_filters()`, and graph/function option setters.
- Execution functions are `__cmd_ftrace()` for live trace output, `__cmd_latency()` for latency histograms, and `__cmd_profile()` for per-function duration aggregation.
- `struct ftrace_profile_data` stores `struct stats` per function in a hashmap for profile mode.

## Control Flow

`cmd_ftrace()` installs signal handlers, verifies CAP_PERFMON or CAP_SYS_ADMIN access, checks tracefs support, reads `ftrace.tracer` config, selects the `trace`, `latency`, or `profile` subcommand, parses the matching option table, validates target settings, builds an evlist map, optionally prepares a workload, and dispatches to the chosen execution function.

Live trace mode creates a tracing instance, resets trace state, applies target, CPU, filter, graph, buffer, inheritance, and tracer options, selects `function` or `function_graph`, opens `trace_pipe`, enables tracing after any requested delay, starts the workload, and relays trace output until a signal or child exit.

Latency mode either delegates to BPF helpers for event-pair or BPF-backed function latency, or forces `function_graph`, parses duration text from `trace_pipe`, fills histogram buckets, updates aggregate stats, and prints the histogram. Profile mode also uses `function_graph`, parses duration lines into per-function stats, sorts by total/avg/max/count/name, and prints a profile table.

## Dependencies

This file depends on tracefs path helpers from `api/fs/tracing_path.h`, perf target and evlist helpers, CPU/thread maps, capability checks, config parsing, pager support, `util/ftrace.h` BPF latency helpers, `util/stat.h`, `util/units.h`, `util/parse-sublevel-options.h`, hashmap utilities, and `api/io.h` line reading.

## Integration Points

`perf ftrace` connects perf's target model to kernel ftrace controls. It uses `evlist__create_maps()` and `evlist__prepare_workload()` to trace existing PIDs/TIDs/CPUs or a launched command. It writes tracefs files such as `current_tracer`, `set_ftrace_pid`, `tracing_cpumask`, `set_ftrace_filter`, `set_graph_function`, `max_graph_depth`, `tracing_thresh`, and option files under `options/`. Latency mode can integrate with BPF skeleton support through `perf_ftrace__latency_*_bpf()` when available.

## Risks

This command mutates live kernel tracing state. The per-run tracing instance limits global impact, but fallback files and unavailable per-instance files still require careful reset and cleanup. Failure paths must disable tracing, close `trace_pipe`, and remove the tracing instance. Duration parsing depends on ftrace text format in `function_graph` output. The helper that appends a newline duplicates the string but writes past the original allocation size, so any change around `__write_tracing_file()` should review buffer sizing carefully. Event-pair latency requires BPF, and capability checks make behavior environment-dependent.

## Test and Build Signals

Build signals include successful compilation with and without BPF skeleton support and with tracefs helpers. Runtime signals include `perf ftrace --funcs`, live trace of a short command, PID/TID/CPU targeting, function and graph filters, graph option writes, latency histograms for a known function, BPF event-pair rejection when BPF is unavailable, profile sorting modes, Ctrl-C cleanup, workload exec failure reporting, and tracefs state returning to `nop` with tracing disabled after errors.
