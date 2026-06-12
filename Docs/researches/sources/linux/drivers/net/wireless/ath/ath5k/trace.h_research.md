# Research: sources/linux/drivers/net/wireless/ath/ath5k/trace.h

## Purpose
This header defines ath5k tracepoints for RX, TX, and TX completion events, with stubbed no-op trace functions when ath5k tracing is not enabled.

## Important APIs/Data Structures
- `TRACE_SYSTEM ath5k` names the trace subsystem.
- `TRACE_EVENT(ath5k_rx)` records the ath5k private pointer, SKB address, and a dynamic copy of the received frame bytes.
- `TRACE_EVENT(ath5k_tx)` records private pointer, SKB address, TX queue number, and a dynamic copy of the transmitted frame bytes.
- `TRACE_EVENT(ath5k_tx_complete)` records private pointer, SKB address, queue number, transmit status, RSSI, and antenna.
- When `CONFIG_ATH5K_TRACER` is disabled or sparse checking is active, `TRACE_EVENT` is redefined to emit static inline no-op trace functions.
- The bottom `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` block enables tracepoint definition when tracing is configured.

## Control Flow
There is no normal driver control flow here. At compile time, the Linux tracepoint generator turns the `TRACE_EVENT` definitions into callable trace hooks. Runtime callers invoke `trace_ath5k_rx()`, `trace_ath5k_tx()`, or `trace_ath5k_tx_complete()`; the calls either record trace entries when enabled or compile to inline no-ops when disabled.

## Dependencies
The header depends on Linux tracepoint infrastructure, SKB layout, `struct ath5k_txq`, and `struct ath5k_tx_status`. It assumes included call sites have complete enough type definitions for fields such as `skb->len`, `skb->data`, `q->qnum`, and transmit status members.

## Integration Points
- Included from ath5k data-path files that want low-overhead tracing hooks.
- Integrated with Kconfig-controlled `CONFIG_ATH5K_TRACER`.
- Emits trace data consumable by ftrace/perf/trace-cmd tooling.
- Captures full frame payload copies in dynamic arrays, making it useful for packet-level diagnosis.

## Risks
- Dynamic frame copies can add overhead and expose packet contents when tracing is enabled.
- Trace header generation is sensitive to `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE`; moving the file requires matching updates.
- Stub behavior must match the callable trace function signatures expected by data-path code.
- Field access in trace definitions can break builds if related structs change.

## Test/Build Signals
- Build with `CONFIG_ATH5K_TRACER=n` verifies no-op stubs.
- Build with tracing enabled verifies tracepoint generation and linkage.
- Runtime signals include visible `ath5k:*` trace events and correct RX/TX/TX-complete records under packet traffic.
