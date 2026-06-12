# Research: sources/linux/tools/tracing/rtla/src/osnoise.c

## Purpose
This file implements osnoise tracefs configuration ownership, restoration, tool allocation, osnoise/hwnoise command dispatch, and common osnoise tracer enablement. It centralizes reads/writes of `osnoise/*` and `tracing_thresh` settings with saved original values.

## Important APIs/Data Structures
Public APIs include `osnoise_set_cpus()`, `osnoise_restore_cpus()`, `osnoise_set_runtime_period()`, `osnoise_restore_runtime_period()`, `osnoise_set_timerlat_period_us()`, `osnoise_set_stop_us()`, `osnoise_set_stop_total_us()`, `osnoise_set_print_stack()`, `osnoise_set_tracing_thresh()`, `osnoise_set_irq_disable()`, `osnoise_set_workload()`, `osnoise_context_alloc()`, `osnoise_get_context()`, `osnoise_put_context()`, `osnoise_init_tool()`, `osnoise_init_trace_tool()`, `osnoise_trace_is_off()`, `osnoise_apply_config()`, `osnoise_enable()`, `osnoise_main()`, and `hwnoise_main()`.

## Control Flow
Setter functions lazily read and save original tracefs values before writing requested values. `osnoise_context_alloc()` initializes sentinel values and reference count; `osnoise_put_context()` restores all touched settings on final put. `osnoise_init_tool()` creates a trace instance and context. `osnoise_apply_config()` sets workload, runtime/period defaults, threshold, and common config. `osnoise_enable()` starts record/tool trace instances, handles warmup, clears buffers, and sets stop thresholds. `osnoise_main()` dispatches default, `top`, or `hist` modes through `run_tool()`.

## Dependencies
It depends on tracefs, pthread/sched-related headers, local `osnoise.h`, trace helpers, and utilities for parsing/formatting. Runtime requires root-level tracefs access and kernel support for osnoise tracer files.

## Integration Points
All RTLA osnoise and timerlat modes use `osnoise_context` to manage shared tracefs settings. `common_apply_config()` calls `osnoise_set_cpus()` and `osnoise_set_workload()`. `timerlat.c` uses timerlat-specific setters implemented here.

## Risks
Restoration is best-effort; failed tracefs writes leave kernel tracing settings changed. The runtime/period ordering logic must preserve `runtime <= period`; incorrect values return errors. Option detection via substring search in `osnoise/options` can be fragile if kernel formatting changes. Context reference flags assume single-threaded lifecycle around config teardown.

## Test/Build Signals
Signals include successful writes/restores of `osnoise/cpus`, `runtime_us`, `period_us`, `timerlat_period_us`, stop thresholds, print stack, tracing threshold, and options. Dispatch tests are `rtla osnoise`, `rtla osnoise top`, `rtla osnoise hist`, and `rtla hwnoise`.
