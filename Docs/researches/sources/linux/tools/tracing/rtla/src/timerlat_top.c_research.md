# Research: sources/linux/tools/tracing/rtla/src/timerlat_top.c

## Purpose
`timerlat_top.c` implements the `rtla timerlat top` command, a live per-CPU summary of timer latency. It tracks current, minimum, average, and maximum values for IRQ, timerlat thread, and optional user return latency.

## Important APIs/Data Structures
`struct timerlat_top_cpu` holds per-CPU counters and summary fields for IRQ/thread/user contexts. `struct timerlat_top_data` owns the CPU array. `timerlat_top_ops` exposes the command implementation through the RTLA `tool_ops` interface.

## Control Flow
`timerlat_top_parse_args()` initializes defaults, parses stop thresholds, workload mode, trace/action options, quiet mode, `--aa-only`, and BPF action configuration. `timerlat_init_top()` allocates state and registers a handler for `ftrace:timerlat`. The main loop either uses tracefs `top_main_loop()` or BPF polling. In BPF mode it repeatedly pulls summary maps, prints unless quiet, handles threshold actions, restarts tracing when allowed, and stops when user workloads exit.

## Dependencies
The file depends on `timerlat.h`, `timerlat_aa.h`, `timerlat_bpf.h`, common RTLA loops, trace sequence formatting, libtraceevent callbacks, and global CPU iteration helpers.

## Integration Points
It integrates with BPF map readers for current/count/min/max/sum, tracefs event handlers for non-BPF operation, RTLA action handling, auto-analysis, trace saving, workload dispatch, and scheduler/cgroup configuration.

## Risks
Terminal clearing is disabled only in debug or quiet cases, so output mode matters for automated logs. `--aa-only` skips normal stats, which can surprise callers expecting tabular output. BPF mode must detach after the loop; premature returns before detach would leak tracing state if callers change the control flow.

## Test/Build Signals
Built as part of RTLA. Functional tests need root, tracefs, the kernel timerlat tracer, and optionally BPF support. Shared parse and priority behavior is partially covered by RTLA unit tests and shell tests.
