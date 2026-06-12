# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mei/trace-data.h

## Purpose
This header defines the device tracing event for SAP packet data payloads when `CONFIG_IWLWIFI_DEVICE_TRACING` is enabled. When tracing is disabled, it provides a no-op `trace_iwlmei_sap_data()` macro.

## Important APIs/data structures
The file defines `enum iwl_sap_data_trace_type` with RX-to-air, TX-from-air, dropped-RX, and TX-DHCP data categories. `iwlmei_sap_data_offset()` returns the SAP header length to skip for each category. `TRACE_EVENT(iwlmei_sap_data)` records a dynamic data array and trace type from an skb.

## Control flow
Trace callers pass an skb and trace type. The tracepoint computes the payload offset, copies skb bytes after the SAP or callback header into the dynamic trace buffer, and prints trace type plus payload length. Unsupported trace types trigger `WARN_ON_ONCE(1)` and fall back to offset zero.

## Dependencies
It depends on Linux tracepoint macros, `skbuff.h`, and `sap.h` for `struct iwl_sap_hdr` and `struct iwl_sap_cb_data`. It participates in the kernel `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` mechanism.

## Integration points
`main.c` calls `trace_iwlmei_sap_data()` when adding RX/TX SAP data to rings, dropping air frames, and sending CSME-originated frames to air. `trace.c` creates the tracepoints by including this header with `CREATE_TRACE_POINTS`.

## Risks
The dynamic array length is `skb->len - offset`; callers must only trace skbs that include the expected SAP header for the chosen type. Incorrect trace type selection could underflow or produce misleading captures. Tracing may expose packet data, so it should remain behind device tracing configuration.

## Test/build signals
Build with and without `CONFIG_IWLWIFI_DEVICE_TRACING` verifies both real tracepoints and stubs. Runtime signals are visible `iwlmei_sap_data` events with sensible trace type and lengths when SAP packet paths are exercised.
