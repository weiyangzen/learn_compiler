# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_brcmsmac_tx.h

## Purpose
This header defines brcmsmac transmit-related tracepoints for TX descriptors, TX status, and AMPDU session sizing.

## Important APIs/Data Structures
It declares `TRACE_SYSTEM brcmsmac_tx`. `brcms_txdesc` records the device name and a dynamic byte array copy of a TX descriptor. `brcms_txstatus` records frame length, frame ID, status, timing, sequence, PHY error, and ACK PHY receive status. `brcms_ampdu_session` records aggregate maximums and current aggregate lengths/counts.

## Control Flow
Transmit code calls generated trace helpers while processing descriptors/status and AMPDU sessions. With tracing enabled, events copy relevant fields into trace buffers; without tracing, `brcms_trace_events.h` provides no-op stubs.

## Dependencies
It depends on Linux tracepoint infrastructure and device names. Descriptor bytes are intentionally opaque to the tracepoint and interpreted by consumers that understand D11 TX header layout.

## Integration Points
`ampdu.c` calls `trace_brcms_txdesc()` during AMPDU TX status processing. Other TX paths can use `trace_brcms_txstatus()` and `trace_brcms_ampdu_session()` through the aggregated trace header.

## Risks
Dynamic descriptor copying depends on correct descriptor length at call sites; too short loses data and too long risks copying unrelated memory. Trace format changes affect debugging tools. Generated trace helpers must be available in both tracing and no-tracing builds.

## Test/Build Signals
Build with and without `CONFIG_BRCM_TRACING` validates trace definitions and stubs. Runtime validation is enabling `brcmsmac_tx` trace events during traffic and confirming descriptor/status/AMPDU records are emitted.
