# Research: sources/linux/include/trace/events/csd.h

## Purpose
This header defines the `csd` trace system for call-single-data and SMP call-function execution. It records queued cross-CPU callbacks and callback function entry/exit.

## Important APIs/Data Structures
Tracepoints are `csd_queue_cpu`, `csd_function_entry`, and `csd_function_exit`. The `csd_function` class records `smp_call_func_t` and `call_single_data_t *`; `csd_queue_cpu` also records target CPU and callsite.

## Control Flow
Queueing code emits `csd_queue_cpu` when scheduling work for another CPU, storing CPU, callsite, callback, and CSD pointer. Execution code emits entry and exit around the callback function using the shared class.

## Dependencies
It includes `linux/tracepoint.h` and relies on SMP call types being visible at call sites.

## Integration Points
The generated `csd:*` events integrate with scheduler and SMP diagnostics for tracking cross-CPU function calls, delayed callbacks, and callback latency.

## Risks
The event records raw pointers and symbolized callsites, which are useful diagnostically but sensitive. Callsite is passed as `unsigned long` and cast to `void *` for symbol printing.

## Test/Build Signals
Signals include generated queue/entry/exit formats, symbolized callsites and functions in trace output, and matching CSD pointer values from queue to execution.
