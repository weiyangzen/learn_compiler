# Research: sources/linux/drivers/net/wireless/ath/ath12k/trace.h

## Purpose
This header declares ath12k trace events for packet log data, PPDU stats, RX descriptors, and WMI diagnostics. It also provides inline no-op event functions when ath12k tracing is disabled.

## Important APIs and Data Structures
- `TRACE_EVENT(ath12k_htt_pktlog, ...)` records device index, buffer size, and packet log payload.
- `TRACE_EVENT(ath12k_htt_ppdu_stats, ...)` records PPDU stats payloads.
- `TRACE_EVENT(ath12k_htt_rxdesc, ...)` records RX descriptor data.
- `TRACE_EVENT(ath12k_wmi_diag, ...)` records WMI diagnostic payloads.
- Each event stores `device`, `driver`, `buf_len`, and a dynamic byte array where appropriate.

## Control Flow
When tracing is enabled, Linux trace macros generate event classes, fast assignment code, and print formatting. When tracing is disabled by the ath12k-specific guard, the local macro replacement emits empty inline functions matching trace call signatures.

## Dependencies
The header depends on Linux `tracepoint.h`, ath12k `core.h`, and trace include conventions using `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace`. It relies on caller-provided `struct ath12k_base` for device identity.

## Integration Points
Datapath, WMI, and debug code can call the generated trace functions to publish binary diagnostic payloads without open-coding tracepoint metadata. `trace.c` includes this header with `CREATE_TRACE_POINTS` to instantiate the events.

## Risks
Dynamic array sizes come from runtime buffer lengths, so callers must pass valid pointers and lengths. Trace print formatting shows payloads as hex arrays; overly large buffers can create high trace volume. The local disabled-tracing macro must continue matching the generated trace function signatures to avoid build drift.

## Test and Build Signals
Build with tracing enabled and disabled. Runtime validation should confirm the four ath12k events appear in tracefs and that enabling them captures payload lengths and hex dumps without crashing under packet log or WMI diagnostic traffic.
