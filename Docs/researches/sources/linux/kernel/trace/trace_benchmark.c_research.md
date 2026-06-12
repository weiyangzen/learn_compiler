# Research: sources/linux/kernel/trace/trace_benchmark.c

## Purpose
`trace_benchmark.c` implements the runtime side of the `benchmark_event` tracepoint. When that tracepoint is enabled, it starts a kernel thread that repeatedly emits the event and measures the cost of writing it.

## Important APIs/Data Structures
- `trace_benchmark_reg()` starts the `event_benchmark` kthread when the tracepoint is registered.
- `trace_benchmark_unreg()` stops the thread and resets collected statistics.
- `trace_do_benchmark()` performs one measurement and formats the next event string.
- Static state tracks `bm_total`, `bm_totalsq`, `bm_last`, `bm_max`, `bm_min`, `bm_first`, `bm_cnt`, average, standard deviation, and the printable `bm_str`.
- `ok_to_run_trace_benchmark()` sets `ok_to_run` through `early_initcall`.

## Control Flow
Enabling `benchmark_event` invokes `trace_benchmark_reg()` through the trace event's register callback. The new kthread waits briefly, then loops until stopped. Each iteration checks that the tracepoint is active and tracing is on, disables local IRQs, timestamps with `trace_clock_local()`, calls `trace_benchmark_event()`, timestamps again, and updates statistics. The first write is reported separately as a cold-cache measurement. Disabling the tracepoint calls `trace_benchmark_unreg()`, stops the thread, and clears counters.

## Dependencies
The file depends on kthreads, scheduler rescheduling, local trace clocks, tracepoint code generated from `trace_benchmark.h`, and global tracing state via `tracing_is_on()`.

## Integration Points
- `trace_benchmark.h` wires `trace_benchmark_reg()` and `trace_benchmark_unreg()` into `TRACE_EVENT_FN`.
- Trace users enable or disable the event via the normal trace event controls.
- The emitted event is recorded in the standard ftrace ring buffer and can be consumed by tracefs readers or perf tracepoint consumers.

## Risks
- The thread intentionally burns CPU while the event is enabled, using `cond_resched_tasks_rcu_qs()` only to yield and report RCU Tasks quiescent states.
- Statistics freeze after `bm_cnt > UINT_MAX` to avoid overflow in average/stddev accounting.
- The event cannot be started from the kernel command line before `early_initcall` has set `ok_to_run`.
- `bm_totalsq += delta * delta` assumes measured deltas remain small enough for practical accumulation before the freeze point.

## Test/Build Signals
- Build requires event tracing and generated tracepoint support for `trace_benchmark.h`.
- Runtime signal is that enabling `benchmark:benchmark_event` creates an `event_benchmark` kthread and trace output progresses from `START` to first/last/max/min/avg/std statistics.
- Disabling the event should remove the kthread and reset the output state for a later enable.
