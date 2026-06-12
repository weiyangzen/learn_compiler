# Research: sources/linux/include/trace/events/hw_pressure.h

## Purpose
`hw_pressure.h` defines a scheduler-facing tracepoint for hardware pressure updates on a CPU.

## Important APIs/data structures
- `TRACE_SYSTEM` is `hw_pressure`.
- Trace events: `hw_pressure_update`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `hw_pressure_update` records the current hardware pressure value and CPU number.

## Control flow
Architecture or scheduler code emits the event when pressure/capacity information changes for a CPU.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; pressure values are supplied by scheduler topology or arch-specific code.

## Integration points
Feeds performance diagnostics for capacity reduction due to thermal, frequency, or hardware constraints.

## Risks
The trace does not encode the root cause of pressure; consumers must correlate with thermal/cpufreq/platform events.

## Test/build signals
Compile signal is tracepoint prototype agreement; runtime signal is `events/hw_pressure/hw_pressure_update` on platforms that update hardware pressure.
