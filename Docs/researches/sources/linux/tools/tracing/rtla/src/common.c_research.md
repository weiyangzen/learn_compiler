# Research: sources/linux/tools/tracing/rtla/src/common.c

## Purpose
This file implements shared RTLA command runtime: common option parsing, trace signal handling, common tracefs configuration, threshold action handling, the generic `run_tool()` lifecycle, and reusable top/hist main loops.

## Important APIs/Data Structures
Global state includes `trace_inst`, `stop_tracing`, and `nr_cpus`. Public functions include `getopt_auto()`, `common_parse_options()`, `common_apply_config()`, `common_threshold_handler()`, `run_tool()`, `top_main_loop()`, `hist_main_loop()`, `osn_set_stop()`, and `common_usage()`.

## Control Flow
`run_tool()` is the central lifecycle: set CPU count, parse mode-specific args, initialize an `osnoise_tool`, apply configs, enable tracer, optionally adjust scheduling/cgroup, allocate trace-output instance, start user workload if requested, enable measurement, set stop signals/duration, run the mode loop, stop user workload, print stats, run end actions, classify pass/fail, invoke analysis, and clean up actions/tools/context. `top_main_loop()` and `hist_main_loop()` sleep, iterate registered trace events, print stats or update histograms, detect stopped tracing, perform threshold actions, and optionally restart tracing on continue.

## Dependencies
It depends on pthreads, signals, sysinfo CPU count, getopt, libtracefs/libtraceevent through local trace helpers, action handling, timerlat user workload helpers, and utility parsing/scheduling/cgroup helpers.

## Integration Points
Every osnoise/timerlat mode supplies a `struct tool_ops` consumed by `run_tool()`. `common_parse_options()` handles shared CLI flags for CPU masks, cgroup, debug, duration, extra events, housekeeping CPUs, and priority. `common_apply_config()` writes osnoise CPUs and workload options via `osnoise.c`.

## Risks
`run_tool()` exits the process directly, so tool callbacks are not reusable library calls. Cleanup calls `trace_events_destroy(&tool->record->trace, ...)` even when `tool->record` may be null in some error paths, which requires careful invariant checking. Signal handling uses global `trace_inst`, so only one active top-level tool is expected.

## Test/Build Signals
Signals include successful parsing of common options, SIGINT/SIGALRM stopping traces, trace-output actions allocating record instances, user workload dispatch and shutdown, threshold continue restart behavior, and cleanup restoring contexts and freeing actions.
