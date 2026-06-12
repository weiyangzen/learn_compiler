# Research: sources/linux/drivers/net/wireless/ath/ath6kl/debug.h

## Purpose

`debug.h` declares ath6kl logging, debug masks, target stats access, and optional debug helpers. It is the compile-time boundary that lets the rest of the driver call debug APIs regardless of whether `CONFIG_ATH6KL_DEBUG` is enabled.

## Important APIs and Data Structures

`enum ATH6K_DEBUG_MASK` defines bit masks for credit, WLAN TX/RX, BMI, HTC, HIF, IRQ, WMI, tracing, scatter, cfg80211, raw bytes, aggregation, SDIO, boot, suspend, USB, and recovery logging. The always-declared APIs are `ath6kl_printk()`, `ath6kl_info()`, `ath6kl_err()`, `ath6kl_warn()`, and `ath6kl_read_tgt_stats()`. `enum ath6kl_war` identifies debug workaround counters, currently `ATH6KL_WAR_INVALID_RATE`.

When debug is enabled, the header declares `ath6kl_dbg()`, `ath6kl_dbg_dump()`, register and credit dump helpers, firmware-log and roam-table event hooks, keepalive/disconnect debug setters, debug initialization, debugfs initialization, and cleanup. When debug is disabled, these helpers become inline no-ops or simple success returns.

## Control Flow

Callers do not branch around `CONFIG_ATH6KL_DEBUG`; they call the debug API directly. In debug builds, calls route to logging, tracepoints, debugfs support, and cached debug state. In non-debug builds, inline stubs remove most work at compile time while keeping call sites type-checked.

## Dependencies

The header includes `hif.h` for interrupt register types and `trace.h` for trace integration. It forward-uses `struct ath6kl`, `struct ath6kl_device`, `struct htc_target`, and HIF interrupt register structures through included headers.

## Integration Points

HIF interrupt handling uses `ath6kl_dump_registers()` and debug masks. HTC mailbox credit handling uses `dump_cred_dist_stats()`. WMI event handlers integrate through firmware-log, roam-table, keepalive, and disconnect-timeout hooks. Core initialization and cleanup call the debug init/cleanup APIs.

## Risks

The `ATH6KL_DBG_ANY` mask is `0xffffffff`, so debug-mask width assumptions matter. Stubbed functions must match real signatures exactly; otherwise debug-disabled builds can diverge from debug-enabled builds. Because debug-only helpers can have side effects in debug builds, callers should not rely on them for required non-debug behavior.

## Test and Build Signals

The key build signal is successful compilation under both debug and non-debug configurations. Runtime signals in debug builds include debug-mask-filtered logs, tracepoint emission, and debugfs setup/cleanup. In non-debug builds, code paths that call debug helpers should continue to operate without side effects.
