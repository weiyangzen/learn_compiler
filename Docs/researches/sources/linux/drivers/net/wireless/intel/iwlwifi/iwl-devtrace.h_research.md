# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.h

## Purpose
This header is the umbrella interface for iwlwifi device tracepoints. It defines packet filtering helpers, RX trace-length calculation, tracepoint no-op fallbacks, shared device-name trace macros, and includes the individual trace event headers.

## Important APIs/Data Structures
Helpers are `iwl_trace_data`, `iwl_rx_trace_len`, and `maybe_trace_iwlwifi_dev_rx`. Shared macros are `DEV_ENTRY` and `DEV_ASSIGN`. It declares `__trace_iwlwifi_dev_rx` and, when tracing is enabled, declares RX tracepoints for `tracepoint_enabled()` checks.

## Control Flow
`iwl_trace_data` examines an skb's IEEE80211 header and TX status flags to decide whether to trace payload data. It suppresses regular data frames but keeps frames requesting TX status and probable EAPOL frames. `iwl_rx_trace_len` returns full length for non-RX-MPDU commands and a shortened header-only length for data MPDUs. `maybe_trace_iwlwifi_dev_rx` calls the heavy helper only when RX or RX-data tracepoints are enabled.

When device tracing is disabled or sparse is checking, trace macros are redefined to inline no-ops so callers compile without tracing overhead.

## Dependencies
It depends on skbuff, IEEE80211/mac80211/cfg80211 headers, `iwl-trans.h`, Linux tracepoint/device headers, and the included trace event headers for IO, ucode, messages, data, and main iwlwifi events.

## Integration Points
Transport TX/RX/IO paths include this header to emit tracepoints. `iwl-debug.c` uses message tracepoints through this umbrella include. `iwl-devtrace.c` provides the single tracepoint definition site.

## Risks
Packet parsing assumes sufficient skb length for header fields and RFC1042/EAPOL probing; comments accept possible false positives because tracing is diagnostic. Incorrect RX command header size in `trans->conf` can produce wrong trace slicing. No-op macro redefinitions must stay compatible with all included trace event signatures.

## Test/Build Signals
Build with tracing enabled, disabled, and sparse. Runtime tests should verify `maybe_trace_iwlwifi_dev_rx` avoids work when tracepoints are disabled, RX trace shortening for data MPDUs, and TX payload filtering for normal data, status-requested frames, and EAPOL-like frames.
