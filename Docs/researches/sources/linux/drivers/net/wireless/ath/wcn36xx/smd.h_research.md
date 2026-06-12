# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/smd.h

## Purpose
`smd.h` exposes the WCN36XX SMD/HAL control-plane interface used by the rest of the driver. It defines shared constants, a small response status structure, the queued indication wrapper, and prototypes for firmware control, scan, BSS/STA, key, power, offload, BA, stats, and rpmsg response processing operations.

## Important APIs and Data Structures
- `WCN36XX_NV_FRAGMENT_SIZE`, `WCN36XX_HAL_BUF_SIZE`, and `HAL_MSG_TIMEOUT` define transfer sizing and synchronous wait behavior.
- `WCN36XX_SMSM_WLAN_TX_ENABLE` and `WCN36XX_SMSM_WLAN_TX_RINGS_EMPTY` are shared-state bits used around WLAN TX enable/ring-empty signaling.
- `enum wcn36xx_fw_msg_result` names firmware response statuses used by status-check paths.
- `struct wcn36xx_fw_msg_status_rsp` is the common response payload for many HAL commands.
- `struct wcn36xx_hal_ind_msg` wraps asynchronous indication payloads for workqueue processing with a flexible counted `msg[]` buffer.
- Function prototypes group the SMD API into open/close, firmware load/start/stop, scan, STA/BSS, beacon/probe templates, keys, power save, stats, BA, multicast/offload, GTK, suspend/resume, beacon filter, and rpmsg receive entry points.

## Control Flow
- Callers initialize the SMD side with `wcn36xx_smd_open()`, use the exported command helpers during device operation, and tear down the indication workqueue with `wcn36xx_smd_close()`.
- Synchronous commands declared here are implemented as request/response transactions in `smd.c`.
- `wcn36xx_smd_rsp_process()` is the external receive callback that bridges rpmsg arrivals into either command completions or queued indications.

## Dependencies
- Includes `wcn36xx.h`, which brings in mac80211/cfg80211-facing types and driver private structures.
- Uses kernel `list_head`, flexible array allocation conventions, rpmsg device forward declaration, and many HAL types declared outside this header.
- Prototypes depend on mac80211 structures such as `ieee80211_vif`, `ieee80211_sta`, `sk_buff`, and cfg80211 scan/station structures.

## Integration Points
- Main driver setup and teardown use `wcn36xx_smd_open()` and `wcn36xx_smd_close()`.
- mac80211 operation handlers call the scan, association, key, power, and offload helpers.
- `testmode.c` uses `wcn36xx_smd_process_ptt_msg()` for factory/PTT test payloads.
- TX/RX and stats paths rely on `wcn36xx_smd_get_stats()` and BA helpers to coordinate with firmware aggregation state.

## Risks
- Because this header is included by `wcn36xx.h` and also includes `wcn36xx.h`, forward declarations and include guards are important to avoid recursive include problems.
- ABI-related constants are part of the firmware contract; changing them would affect transfer sizes and timeout behavior globally.
- The API surface is broad and exposes low-level firmware concepts to many call sites, increasing the chance of ordering mistakes by callers.

## Test and Build Signals
- Header compile health is visible through all WCN36XX objects because the SMD prototypes are widely included.
- Build failures will usually appear as missing HAL struct declarations, changed mac80211/cfg80211 signatures, or include recursion issues.
- Runtime signals are indirect: successful firmware start, scan, association, key operations, offloads, and indication handling confirm that declared entry points match their implementations.
