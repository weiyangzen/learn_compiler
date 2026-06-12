# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/smd.c

## Purpose
`smd.c` implements the WCN36XX host-to-firmware HAL control plane over rpmsg/SMD. It builds request messages in the shared `wcn->hal_buf`, serializes them with `wcn->hal_mutex`, sends them with `rpmsg_send()`, waits for matching firmware responses through `wcn->hal_rsp_compl`, and processes asynchronous firmware indications on a dedicated workqueue.

## Important APIs and Data Structures
- Configuration tables `wcn36xx_cfg_vals` and `wcn3680_cfg_vals` define firmware TLV defaults selected by `wcn->rf_id`.
- `put_cfg_tlv_u32()` appends HAL config TLVs to `wcn->hal_buf` while enforcing `WCN36XX_HAL_BUF_SIZE`.
- Message helpers `INIT_HAL_MSG`, `INIT_HAL_MSG_V1`, `INIT_HAL_PTT_MSG`, `PREPARE_HAL_BUF`, and `PREPARE_HAL_PTT_MSG_BUF` normalize header version/length setup and buffer copy behavior.
- Public control APIs include firmware start/stop/NV load, scan setup, BSS/STA configuration, key install/remove, BA session setup, stats, power save, host offloads, GTK offload, channel switch, PTT test messages, multicast filtering, and beacon filtering.
- Response and indication state lives in `struct wcn36xx`: `hal_buf`, `hal_rsp_len`, `hal_mutex`, `hal_rsp_compl`, `hal_ind_wq`, `hal_ind_work`, `hal_ind_lock`, and `hal_ind_queue`.

## Control Flow
- Synchronous commands follow a common pattern: lock `hal_mutex`, initialize a HAL request, populate fields, copy or write it into `hal_buf`, call `wcn36xx_smd_send_and_wait()`, validate the response with either `wcn36xx_smd_rsp_status_check()` or a command-specific parser, then unlock.
- `wcn36xx_smd_send_and_wait()` dumps the outgoing message when debugging is enabled, initializes completion, sends via rpmsg, waits up to `HAL_MSG_TIMEOUT`, and reports timeout or transport errors.
- `wcn36xx_smd_rsp_process()` is the rpmsg receive callback. Known response message types are copied into `hal_buf`, `hal_rsp_len` is set, and the completion is signaled. Known indication types are copied into allocated `wcn36xx_hal_ind_msg` objects and queued to `hal_ind_wq`.
- `wcn36xx_ind_smd_work()` drains the indication queue and dispatches TX completion, scan offload, missed beacon, delete-station-context, and register-info indications to local handlers.
- STA/BSS configuration chooses v0 or v1 HAL layouts based on firmware version and RF variant. Responses update driver-private indexes and DPU descriptor/signature fields used later by TX.

## Dependencies
- Kernel rpmsg, firmware loading, bit operations, Ethernet helpers, completion, mutex, workqueue, list, and skb/mac80211/cfg80211 APIs.
- WCN36XX internal contracts from `smd.h`, `wcn36xx.h`, `hal.h`, `firmware.h`, `txrx.c`/`txrx.h`, and DXE callbacks such as `wcn36xx_dxe_tx_ack_ind()`.
- Firmware ABI constants and packed HAL message structures define all request and response layouts.

## Integration Points
- mac80211 lifecycle code calls these APIs for scan, association, AP operation, channel switch, keys, power save, WoWLAN offloads, BA setup, and stats.
- `testmode.c` routes PTT payloads through `wcn36xx_smd_process_ptt_msg()`.
- `txrx.c` depends on STA/BSS indexes filled by config responses to build TX descriptors.
- Firmware indications call back into mac80211 with `ieee80211_scan_completed()`, `ieee80211_beacon_loss()`, `ieee80211_connection_loss()`, and low-ack reporting.

## Risks
- `hal_buf` is a single shared buffer; every synchronous path must hold `hal_mutex` or response data can be corrupted.
- Message length and packed ABI mismatches can cause firmware rejection or host memory corruption; variable-length commands require careful size accounting.
- `wcn36xx_smd_rsp_process()` trusts `msg_header` after receiving `buf`; malformed short rpmsg payloads would be dangerous if the transport delivered invalid data.
- Several paths map firmware status values directly to return codes, so callers may receive firmware-specific non-Linux errors.
- Indication queue allocation uses `GFP_ATOMIC`; low-memory paths can drop firmware events.
- Firmware-version branches make BSS/STA fields sensitive to exact version detection.

## Test and Build Signals
- Build coverage requires `CONFIG_WCN36XX` and rpmsg/QCOM WLAN support; IPv6 offload code is compiled only when `CONFIG_IPV6` is enabled.
- Useful compile signals are packed-structure layout warnings, missing HAL constants, and type changes in cfg80211/mac80211 APIs.
- Runtime validation should cover firmware start/NV load, scan completion/abort, station association, AP start/stop, key install/remove, BA setup, suspend/resume offloads, and SMD timeout handling.
- Debug masks `WCN36XX_DBG_SMD`, `WCN36XX_DBG_HAL`, and dump variants provide the strongest runtime trace signal.
