# Research: sources/linux/include/trace/events/nmi.h

## Purpose
Defines the `nmi` trace system for measuring non-maskable interrupt handler execution.

## Important APIs/Data Structures
`TRACE_EVENT(nmi_handler)` records the handler name and elapsed delta using `ktime`-based data.

## Control Flow
NMI infrastructure emits the event after or around handler execution; the event stores a string identifier and duration-like value for reporting handler latency.

## Dependencies
Includes `linux/ktime.h` and `linux/tracepoint.h`.

## Integration Points
The generated NMI tracepoint supports latency analysis for low-level interrupt handling and can be consumed with ftrace/perf when NMI tracing is enabled.

## Risks
NMI context has strict constraints; call sites must avoid unsafe operations and rely on tracepoint infrastructure being NMI-safe for enabled configurations. Handler names must remain valid strings.

## Test/Build Signals
Build validates the tracepoint in architectures/configurations that include it. Runtime signals are `nmi:nmi_handler` records with plausible handler names and timing deltas.
