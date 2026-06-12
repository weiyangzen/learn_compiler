# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_trace.c

## Purpose
Tracepoint instantiation unit for mt76x02 trace events. It includes the trace header with `CREATE_TRACE_POINTS` so the shared trace events are emitted exactly once.

## Important APIs/Data Structures
The only important API is the tracepoint definition mechanism: `CREATE_TRACE_POINTS` followed by inclusion of `mt76x02_trace.h`.

## Control Flow
There is no runtime control flow beyond compile-time tracepoint generation. Other files call the generated trace functions/macros when IRQs, TX status polling, TX done, and TX status fetches occur.

## Dependencies
Depends on Linux tracepoint infrastructure and the event declarations in `mt76x02_trace.h`.

## Integration Points
Integrated by the build as the object that materializes trace events consumed by `mt76x02_mac.c` and `mt76x02_mmio.c`.

## Risks
If this unit is omitted or duplicated, trace symbols can be missing or multiply defined. Trace format changes must stay compatible with event callers.

## Test/Build Signals
Build signal is successful link of tracepoint symbols. Runtime signal is event availability under ftrace/perf tracing for mt76x02 IRQ and TX status paths.
