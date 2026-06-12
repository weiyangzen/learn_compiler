# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac.h

## Purpose
This header defines core brcmsmac tracepoints for timer, deferred procedure call, and MAC interrupt status events.

## Important APIs/Data Structures
It declares `TRACE_SYSTEM brcmsmac` and defines `TRACE_EVENT(brcms_timer)`, `TRACE_EVENT(brcms_dpc)`, and `TRACE_EVENT(brcms_macintstatus)`. Trace records capture timer fields, DPC data, device name, ISR context, MAC interrupt status, and mask values.

## Control Flow
When `CONFIG_BRCM_TRACING` is enabled, including this header with tracepoint generation emits trace definitions through `trace/define_trace.h`. Otherwise, `brcms_trace_events.h` can replace trace macros with inline no-op stubs.

## Dependencies
It depends on Linux tracepoint infrastructure and brcmsmac timer/device types visible to includers. The trace include path and file macros are set for local trace generation.

## Integration Points
The header is included by `brcms_trace_events.h`, which is included by driver code and by `brcms_trace_events.c` for tracepoint creation. Runtime callers use generated `trace_brcms_timer()`, `trace_brcms_dpc()`, and `trace_brcms_macintstatus()` helpers.

## Risks
Tracepoint prototypes must match call sites exactly. Changing record fields affects users consuming ftrace/perf trace formats. The generated trace include path must remain consistent with the file location.

## Test/Build Signals
Build with `CONFIG_BRCM_TRACING` verifies trace generation. Build without tracing verifies no-op macro fallback. Runtime validation is trace event visibility and correctly formatted timer/DPC/MAC interrupt records.
