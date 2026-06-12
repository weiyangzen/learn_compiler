# Research: sources/linux/drivers/net/wireless/ath/ath10k/trace.h

## Purpose
Defines ath10k trace events for logging, WMI, HTT, TX/RX headers and payloads, RX descriptors, and diagnostic data. It also provides disabled-tracing stubs.

## Important APIs/Data Structures
Events include `ath10k_log_err/warn/info/dbg/dbg_dump`, `ath10k_wmi_cmd`, `ath10k_wmi_event`, `ath10k_htt_stats`, `ath10k_wmi_dbglog`, `ath10k_htt_pktlog`, `ath10k_htt_tx`, `ath10k_txrx_tx_unref`, `ath10k_tx_hdr`, `ath10k_tx_payload`, `ath10k_rx_hdr`, `ath10k_rx_payload`, `ath10k_htt_rx_desc`, `ath10k_wmi_diag_container`, and `ath10k_wmi_diag`. `ath10k_frm_hdr_len()` safely caps header trace length to buffer length.

## Control Flow
Trace macros expand to real tracepoint definitions when tracing is enabled. If `CONFIG_ATH10K_TRACING` is disabled, macros create inline empty functions and disabled predicates, allowing call sites to compile without runtime tracing.

## Dependencies
Depends on Linux tracepoint infrastructure, ath10k core state, mac80211 header length helpers, dynamic trace arrays, and the trace include path/file convention used by `trace.c`.

## Integration Points
Debug, WMI, HTT, TX/RX, and diagnostic code call these trace functions for observability. Header/payload event classes split 802.11 frame headers from payload bytes while guarding short buffers.

## Risks
Tracepoints can copy variable-length buffers, so callers must pass valid lengths. Header length calculation reads frame control and must remain bounded for corrupt RX frames. Event ABI names and fields are user-visible through tracing tools.

## Test/Build Signals
Compile with tracing enabled and disabled. Runtime signals include visible ath10k trace events and sane captured lengths for WMI/HTT buffers and malformed frame traces.
