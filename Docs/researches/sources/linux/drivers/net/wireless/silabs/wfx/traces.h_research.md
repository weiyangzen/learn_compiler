# Research: sources/linux/drivers/net/wireless/silabs/wfx/traces.h

## Purpose
This header defines Linux tracepoints for the Silabs WFX wireless driver. It turns host interface messages, register I/O, piggyback control values, bottom-half statistics, transmit confirmations, and queue state into traceable events consumable through the kernel tracing infrastructure.

## Important APIs/data structures
The key APIs are `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` definitions for `hif_send`, `hif_recv`, `io_write`, `io_read`, `io_write32`, `io_read32`, `piggyback`, `bh_stats`, `tx_stats`, and `queues_stats`. Symbol tables are generated for HIF message IDs, HIF MIB IDs, and WFX register IDs via `TRACE_DEFINE_ENUM` plus `__print_symbolic`. Event payloads reference `struct wfx_hif_msg`, `struct wfx_hif_cnf_tx`, `struct sk_buff`, `struct wfx_dev`, `struct wfx_vif`, and `struct wfx_queue`.

## Control flow
The header first declares symbolic enum values, then redefines the same macros into printable `{ value, name }` maps. HIF trace events snapshot message metadata and a bounded body prefix. I/O events snapshot register, optional indirect address, and a bounded byte buffer. TX and queue events derive higher-level diagnostics from confirmation payloads and mac80211 TX metadata.

## Dependencies
It depends on Linux tracepoint headers, mac80211 types, and local WFX headers `bus.h`, `hif_api_cmd.h`, `hif_api_mib.h`, and indirectly the queue/device types used by queue tracing.

## Integration points
Callers use wrapper macros such as `_trace_hif_send`, `_trace_hif_recv`, `_trace_io_write`, and `_trace_tx_stats`. `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` make this header the tracepoint definition unit.

## Risks
Trace event fast paths parse variable-length firmware messages and copy bounded payloads; length calculations must remain consistent with `struct wfx_hif_msg`. `tx_stats` assumes the local WFX rate table ordering matches `main.c`. Queue tracing assumes at most two VIFs and indexes `IEEE80211_NUM_ACS * 2`.

## Test/build signals
Build signals are tracepoint macro expansion, successful inclusion from the WFX trace object, and no duplicate trace definitions. Runtime signals are readable trace events under ftrace/perf and meaningful symbolic HIF/MIB/register names.
