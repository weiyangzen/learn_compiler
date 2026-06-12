# Research: sources/linux/include/trace/events/irq.h

## Purpose
`irq.h` defines interrupt and softirq/tasklet tracepoints for handler entry/exit, softirq state, and tasklet execution.

## Important APIs/data structures
- `TRACE_SYSTEM` is `irq`.
- Trace events: `irq_handler_entry`, `irq_handler_exit`, `softirq_entry`, `softirq_exit`, `softirq_raise`, `tasklet_entry`, `tasklet_exit`
- Event classes/templates: `softirq`, `tasklet`
- Events record IRQ number, action name, return value, softirq vector with symbolic names, tasklet pointer, and function pointer.

## Control flow
IRQ core emits handler entry before calling an action and exit afterward; softirq/tasklet code emits raise/entry/exit events around deferred work.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; softirq enum mapping depends on kernel softirq definitions.

## Integration points
Central tracing surface for interrupt latency, handler behavior, and deferred work diagnostics.

## Risks
Very high event volume on busy systems; handler names and function pointers require symbol context for analysis.

## Test/build signals
Build validates IRQ tracepoint users; runtime signal is `events/irq/*` during interrupt and softirq activity.
