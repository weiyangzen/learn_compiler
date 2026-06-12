# Research: sources/linux/tools/tracing/rtla/src/timerlat_aa.c

## Purpose
This file implements timerlat auto-analysis. It registers trace event handlers, tracks per-CPU timerlat IRQ/thread latency state and interference sources, and prints root-cause-oriented analysis when timerlat stops on a latency threshold.

## Important APIs/Data Structures
Key structures are `timerlat_aa_data` for per-CPU state and `timerlat_aa_context` for global AA state. Public APIs are `timerlat_aa_init()`, `timerlat_aa_destroy()`, and `timerlat_auto_analysis()`. Event handlers cover timerlat samples, NMI noise, IRQ noise, softirq noise, thread noise, kernel stacks, sched switches, and workqueue starts.

## Control Flow
`timerlat_aa_init()` allocates context/per-CPU data, initializes trace sequences, and registers events. As trace events are collected, handlers update the per-CPU state machine between waiting-for-IRQ and waiting-for-thread phases, record blocking/interference durations, save stack/task text, and track idle-exit latency. `timerlat_auto_analysis()` drains trace events, compares per-CPU latencies with thresholds, prints detailed analysis for CPUs that stopped tracing, and optionally dumps current CPU tasks. `timerlat_aa_destroy()` unregisters events and frees sequences/data.

## Dependencies
It depends on libtraceevent field extraction, libtracefs event enable/disable, RTLA trace sequence helpers, timerlat/osnoise types, function-symbol lookup, and kernel events from `osnoise`, `ftrace`, `sched`, and `workqueue`.

## Integration Points
`timerlat.c` creates a separate `timerlat_aa` trace instance when auto-analysis is enabled, starts it with the timerlat tracer, and invokes `timerlat_auto_analysis()` after a stop. `common_threshold_handler()` can restart the AA trace instance for continue actions.

## Risks
The file stores context in a single static global `__timerlat_aa_ctx`, so only one active AA context is supported. Analysis depends on event ordering and timestamp interpretation across clock sources, with explicit caveats around IRQ start delay. Missing trace events or symbol names reduce diagnostic quality. `timerlat_aa_destroy()` does not clear the global pointer after free.

## Test/Build Signals
Signals include successful AA event registration, threshold-triggered analysis output, stack trace formatting modes, `--dump-tasks` task/kworker output, and clean unregister/free on timerlat exit.
