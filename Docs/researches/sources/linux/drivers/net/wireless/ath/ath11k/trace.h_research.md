# Research: sources/linux/drivers/net/wireless/ath/ath11k/trace.h

## Purpose

`trace.h` declares the ath11k kernel tracepoint set. It captures packet-log payloads, PPDU stats, RX descriptors, structured log messages, WMI command/event buffers, diagnostic data, and peer power-save timing.

## Important APIs/Data Structures

- `TRACE_SYSTEM ath11k` names the trace subsystem.
- `ATH11K_MSG_MAX` bounds formatted debug trace messages.
- Trace events include `ath11k_htt_pktlog`, `ath11k_htt_ppdu_stats`, `ath11k_htt_rxdesc`, `ath11k_wmi_cmd`, `ath11k_wmi_event`, `ath11k_log_dbg`, `ath11k_log_dbg_dump`, `ath11k_wmi_diag`, and `ath11k_ps_timekeeper`.
- `DECLARE_EVENT_CLASS(ath11k_log_event)` and `DEFINE_EVENT()` derive `ath11k_log_err`, `ath11k_log_warn`, and `ath11k_log_info`.
- When `CONFIG_ATH11K_TRACING` is not set, macro overrides create inline no-op trace functions and disabled checks.

## Control Flow

The header first handles multiple inclusion for trace generation, then conditionally replaces tracepoint macros with no-op functions for non-tracing builds. In tracing builds, each `TRACE_EVENT` defines argument types, captured fields, fast assignment logic, and print formatting. At the end, it sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE`, then includes `<trace/define_trace.h>` outside the guard so `trace.c` can instantiate the events.

## Dependencies

The file depends on Linux tracepoint macros, `core.h` for ath11k structures, device name/driver string helpers, dynamic trace arrays, `ETH_ALEN`, and formatted `va_format` handling. Events copy raw buffers, so callers must supply valid pointers and lengths for the duration of the trace call.

## Integration Points

Debug and WMI code can call generated `trace_ath11k_*()` helpers to emit structured records. `trace.c` supplies the storage by defining `CREATE_TRACE_POINTS`. The no-op path lets call sites remain unconditional even when ath11k tracing is disabled.

## Risks

Raw buffer events copy caller-provided lengths into dynamic arrays, so bad lengths can create overhead or expose unexpected data to tracing consumers. `ath11k_log_dbg` truncation is guarded by `WARN_ON_ONCE` when formatted output exceeds `ATH11K_MSG_MAX`. In non-tracing builds, calls compile away to stubs, so diagnostics that depend on trace output will be absent.

## Test/Build Signals

Build signals should cover `CONFIG_ATH11K_TRACING` enabled and disabled. Enabled runtime signals include event files under the ath11k trace system and correctly formatted records for WMI, logging, pktlog, RX descriptor, and power-save events. Disabled runtime behavior should have no trace output and `trace_ath11k_log_dbg_enabled()` returning false.
