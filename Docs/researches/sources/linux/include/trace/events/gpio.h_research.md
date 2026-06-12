# Research: sources/linux/include/trace/events/gpio.h

## Purpose
`gpio.h` defines generic GPIO tracepoints for direction changes and value get/set activity.

## Important APIs/data structures
- `TRACE_SYSTEM` is `gpio`.
- Trace events: `gpio_direction`, `gpio_value`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `gpio_direction` records line number, input/output direction, and error; `gpio_value` records line number, get/set operation, and value.

## Control flow
GPIO core or drivers emit direction events when configuring a line and value events when reading or writing it.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Only requires `linux/tracepoint.h`; payload values come from GPIO subsystem call paths.

## Integration points
Used by GPIO consumers and controller debugging to correlate line state changes with driver behavior.

## Risks
Global GPIO numbers may be less meaningful on descriptor-based systems; high-frequency GPIO polling can flood traces.

## Test/build signals
Build signal is generic tracepoint compilation; runtime signal is `events/gpio/gpio_direction` and `gpio_value` during GPIO operations.
