# Research: sources/linux/include/trace/events/ipi.h

## Purpose
`ipi.h` defines inter-processor interrupt tracepoints for sends, raises, and handler entry/exit.

## Important APIs/data structures
- `TRACE_SYSTEM` is `ipi`.
- Trace events: `ipi_send_cpu`, `ipi_send_cpumask`, `ipi_raise`, `ipi_entry`, `ipi_exit`
- Event classes/templates: `ipi_handler`
- Events capture target CPU/cpumask, callsite, callback pointer, and reason strings.

## Control flow
IPI code emits send events before targeting CPUs, raise events when an IPI reason is asserted, and handler class events on entry/exit.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads are provided by architecture/generic SMP IPI paths.

## Integration points
Used by scheduler, RCU, TLB shootdown, and architecture diagnostics to attribute cross-CPU interrupts.

## Risks
Function pointers need symbolization for readability; IPI frequency can produce large traces quickly.

## Test/build signals
Build signal is arch/generic tracepoint compatibility; runtime signal is `events/ipi/*` during SMP activity.
