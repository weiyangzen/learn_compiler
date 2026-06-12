# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_trace.h

## Purpose
This header declares MT792x tracepoint events, currently the low-power readiness event, and configures trace include metadata for the kernel tracing system.

## Important APIs/Data Structures
The key API is `TRACE_EVENT(lp_event, TP_PROTO(struct mt792x_dev *dev, u8 lp_state), ...)`. Helper macros capture the wiphy name and print `lp ready` or `lp not ready` based on `lp_state`.

## Control Flow
There is no ordinary control flow. The tracepoint macro generates event registration, fast assignment, and print formatting code when included by the tracepoint instantiation file.

## Dependencies
It depends on `<linux/tracepoint.h>` and `mt792x.h` for `struct mt792x_dev` and `mt76_hw()`.

## Integration Points
`mt792x_trace.c` instantiates this header. Runtime code can call the generated tracepoint to report low-power state with a wiphy identifier.

## Risks
Trace format is ABI-like for tooling that parses trace output. The device-to-wiphy lookup assumes a valid `mt792x_dev` and initialized mt76/mac80211 state.

## Test/Build Signals
Build confirms trace macro expansion. Runtime signals include the trace event appearing under tracing facilities and printing the expected wiphy name/state string.
