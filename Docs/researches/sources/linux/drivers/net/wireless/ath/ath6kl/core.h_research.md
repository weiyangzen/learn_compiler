# Research: sources/linux/drivers/net/wireless/ath/ath6kl/core.h

## Purpose

`core.h` is the central public state and interface header for the ath6kl driver. It defines firmware names and capabilities, global driver limits, aggregation state, key/security state, virtual interface state, station/AP state, transport selection, firmware recovery state, and the `struct ath6kl` object that ties HIF, HTC, WMI, cfg80211, firmware images, workqueues, and debug state together.

## Important APIs and Data Structures

The most important structure is `struct ath6kl`, which stores device identity, `wiphy`, runtime state, HIF/HTC operation tables, WMI context, endpoint maps, cookie pools, station tables, firmware blobs, mailbox information, workqueue, debugfs handle, and firmware recovery timers/work. `struct ath6kl_vif` is the per-interface cfg80211/netdev object with connection profile, crypto keys, scan timers, SME state, multicast filter list, target statistics, and aggregation context. `struct ath6kl_sta`, `struct aggr_info`, `struct aggr_info_conn`, and `struct rxtid` model AP station power-save queues and RX aggregation/reorder windows.

The header also defines `enum ath6kl_fw_capability`, `enum ath6kl_state`, `enum ath6kl_dev_state`, `enum ath6kl_hif_type`, and `enum ath6kl_htc_type`, which gate firmware behavior, runtime state transitions, and transport implementation choice. Inline helpers include `ath6kl_vif_from_wdev()`, `ath6kl_priv()`, and `ath6kl_get_hi_item_addr()`. Extern declarations expose core lifecycle, data TX/RX completion, diagnostic access, firmware loading, VIF cleanup, aggregation events, target events, and recovery hooks.

## Control Flow

This header does not implement the driver flow, but it defines the state passed through the flow. Typical initialization creates `struct ath6kl`, fetches firmware according to hardware definitions, attaches a HIF/HTC implementation through operation tables, initializes hardware, waits for HTC/WMI readiness, registers cfg80211 interfaces, and then services WMI events into `ath6kl_vif` and `ath6kl` state. TX control/data paths consume cookies, endpoint maps, and HTC packets; RX paths refill buffers and deliver packets through aggregation logic. Recovery paths mark an `ath6kl_fw_err`, schedule `recovery_work`, and use heartbeat fields inside `fw_recovery`.

## Dependencies

The header depends on Linux networking/cfg80211 primitives (`net_device`, `wireless_dev`, `wiphy`, `sk_buff`, timers, locks, wait queues), and on local ath6kl protocol headers `htc.h`, `wmi.h`, `bmi.h`, and `target.h`. Many constants are shared with WMI and HTC, such as `WMM_NUM_AC`, endpoint IDs, firmware capability bitmaps, target host-interest addresses, and firmware image names.

## Integration Points

`struct ath6kl` is the integration point for HIF (`hif_ops`, `hif_priv`, mailbox info), HTC (`htc_ops`, `htc_target`, endpoint maps), WMI (`wmi`, event callbacks), cfg80211 (`wiphy`, `ath6kl_vif`), firmware loading (`fw_*` buffers and `hw.fw` names), and debug (`debugfs_phy`, optional debug substructure). The declared functions are implemented across core, init, txrx, cfg80211, WMI, recovery, HIF, and HTC files.

## Risks

The header exposes broad mutable state, so locking discipline is critical: `list_lock` protects VIF lists, `lock` protects cookies/TX pending/AMSDU queues, per-VIF `if_lock` protects flags/stats, and multiple station/aggregation queues have their own locks. Incorrect endpoint maps or firmware capability bits can route traffic to the wrong HTC service. Firmware file/version constants are duplicated across hardware families, so adding a hardware revision requires careful consistency. The inline `ath6kl_get_hi_item_addr()` returns zero for unsupported targets, making callers responsible for validating target type.

## Test and Build Signals

Build signals are mostly compile-time: this header must remain consistent with HTC/WMI/BMI/target structure definitions and kernel APIs. Runtime signals include successful firmware selection, HTC target readiness, WMI readiness, cfg80211 VIF registration, TX/RX endpoint setup, and recovery heartbeat behavior. Tests or instrumentation should cover at least SDIO versus USB HIF type selection, mbox versus pipe HTC type selection, multi-VIF limits, cookie exhaustion, RX aggregation reorder behavior, and firmware capability-dependent branches.
