# Research: sources/linux/include/trace/events/sched_ext.h

## Purpose
This header defines tracepoints for scheduler extension (`sched_ext`) diagnostics. It captures textual dump lines, named scheduler-extension counters/events, and load-balancing bypass statistics.

## Important APIs/data structures
The generated APIs are `trace_sched_ext_dump()`, `trace_sched_ext_event()`, and `trace_sched_ext_bypass_lb()`. `sched_ext_dump` stores a dynamic string line. `sched_ext_event` stores a dynamic event name and signed delta. `sched_ext_bypass_lb` records node, CPU count, task count, number balanced, and before/after min/max load metrics.

## Control flow
Scheduler-extension code calls these tracepoints when it emits diagnostic dump output, updates named counters, or evaluates bypass load balancing. The trace events immediately copy the string/scalar arguments into trace buffers and render a compact line through `TP_printk()`.

## Dependencies
The header depends only on `<linux/tracepoint.h>` plus the trace-generation include. It relies on callers to provide stable C strings for the duration of `TP_fast_assign()` and correctly computed balancing statistics.

## Integration points
The tracepoints integrate with sched_ext implementation code and tracingfs under `sched_ext:*`. They are useful for correlating BPF scheduler behavior with kernel load-balancing decisions and for turning internal sched_ext diagnostics into standard ftrace/perf records.

## Risks
The textual dump event is flexible but less structured than numeric events, so downstream parsers can be fragile. Event names are dynamic strings rather than fixed tracepoint names. Load-balance fields must be kept semantically aligned with sched_ext balancing logic or traces become misleading.

## Test/build signals
Build success requires generated `trace_sched_ext_*` functions and no trace include guard issues. Runtime signals are visible `sched_ext` trace events, correctly copied dump strings, and `sched_ext_bypass_lb` records whose before/after min/max values match scheduler-extension load-balancing behavior.
