# Research: sources/linux/tools/tracing/latency/latency-collector.c

## Purpose
This file implements `latency-collector`, a userspace helper for collecting closely spaced ftrace latency events. It configures or observes a latency tracer, watches `tracing_max_latency` with inotify, and uses worker threads to print trace snapshots while trying to avoid systematic loss of clustered latency events.

## Important APIs/Data Structures
Important state includes `ftrace_state` for saved tracer/options/threshold, `print_state` for ticket ordering and active print count, `sleep_table` for random-delay probabilities, and fixed-size `queue` for print requests. Core APIs include `scan_arguments()`, `save_and_disable_tracer()`, `enable_tracer()`, `restore_ftrace()`, `tracing_loop()`, `do_printloop()`, `print_tracefile()`, `set_priority()`, and `cleanup_exit()`.

## Control Flow
`main()` initializes saved state, signal handling, stdout, arguments, status output, print state, optional random probability table, scheduling priority, print queue, print threads, and then enters `tracing_loop()`. `tracing_loop()` saves current ftrace state, resets max latency, watches the max-latency file for `IN_MODIFY`, enables the selected tracer, and creates ticketed print requests. Print threads wait on the queue, optionally random-sleep to sample one event from a cluster, then print the trace file or a skip/lost message. Cleanup prints max latency and restores ftrace settings.

## Dependencies
The tool depends on pthreads, inotify, Linux scheduling APIs, tracefs/libtracefs, ftrace files (`trace`, `tracing_max_latency`, `current_tracer`, `tracing_thresh`, `trace_options`), and root privileges for most tracer configurations.

## Integration Points
It integrates with kernel latency tracers such as `preemptirqsoff`, `preemptoff`, `irqsoff`, `wakeup`, `wakeup_rt`, and `wakeup_dl`. It uses tracefs helpers for discovering tracers and reading/writing ftrace control files.

## Risks
The print queue is intentionally small and can drop events under heavy latency storms. Random-delay logic reduces systematic bias but can skip immediate traces. `-F` can overwrite another active tracer's configuration. Cleanup is best effort; process termination before cleanup can leave ftrace altered. The program exits from many helper paths, so embedding as a library would be unsafe.

## Test/Build Signals
Build requires libtracefs and pthread support. Runtime signals include `--list` output, refusal when another tracer is active without `--force`, correct restoration after SIGINT/SIGTERM, scheduler policy reporting, visible latency printouts on max-latency updates, and warnings for lost events under `-vv`.
