# Research: sources/linux/include/trace/events/intel_ish.h

## Purpose
`intel_ish.h` defines a compact Intel ISH transport dump tracepoint.

## Important APIs/data structures
- `TRACE_SYSTEM` is `intel_ish`.
- Trace events: `ishtp_dump`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `ishtp_dump` records a message string/dump payload supplied by ISHTP code.

## Control flow
ISH transport code emits the dump event at selected diagnostic points with a formatted message.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; depends on ISHTP caller-provided message lifetime at trace assignment.

## Integration points
Gives Intel Integrated Sensor Hub transport code a trace channel for debug dumps.

## Risks
A free-form message is less structured than typed fields and can change without tool awareness.

## Test/build signals
Build signal is tracepoint prototype matching; runtime signal is `events/intel_ish/ishtp_dump` when ISHTP debug paths emit dumps.
