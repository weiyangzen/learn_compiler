# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_mlme_ext.c

## Purpose

`rtw_mlme_ext.c` implements the RTL8723BS driver's lower MLME extension layer for 802.11 management. It initializes channel/rate/MLME extension state, dispatches received management frames, constructs management frames for authentication, association, scanning, beacons, power-save null-data, block-ack negotiation, and SA Query, and bridges firmware/command-thread events back into the higher `mlme_priv` state machine.

The file covers station, AP, and ad-hoc behavior. It owns link-progress timers, site-survey progression, join/create/disconnect command handlers, station add/delete event reporting, and the hardware programming needed around channel, bandwidth, BSSID, security CAM, beaconing, and media state changes.

## Important APIs and Data Structures

- `mlme_sta_tbl[]` maps management subtypes to handlers such as `OnBeacon`, `OnAuth`, `OnAssocReq`, `OnAssocRsp`, `OnDeAuth`, and `OnAction`.
- `OnAction_tbl[]` maps action-frame categories to category handlers, including block-ack, public, HT, and SA Query paths.
- Channel plan tables `RTW_ChannelPlan2G[]`, `RTW_ChannelPlanMap[]`, and `RTW_CHANNEL_PLAN_MAP_REALTEK_DEFINE` seed `mlme_ext_priv.channel_set` and P2P channel-class lists.
- `struct mlme_ext_priv` is the main per-adapter extension state: current channel/bandwidth/offset, scan state, timers, management sequence, event sequence, current rates, retry counters, public-action duplicate cache, and SA Query state.
- `struct mlme_ext_info` carries the active firmware-side link state, selected network, auth/assoc counters, capability bits, HT/WMM/ERP flags, AID, auth algorithm, key index, beacon interval, and per-mac-id station bookkeeping.
- Management TX helpers include `alloc_mgtxmitframe`, `update_mgntframe_attrib`, `dump_mgntframe`, `dump_mgntframe_and_wait`, and `dump_mgntframe_and_wait_ack`.
- Frame issuers include `issue_beacon`, `issue_probersp`, `issue_probereq_ex`, `issue_auth`, `issue_asocrsp`, `issue_assocreq`, `issue_nulldata`, `issue_qos_nulldata`, `issue_deauth_ex`, `issue_action_SA_Query`, and `issue_action_BA`.
- Command handlers include `setopmode_hdl`, `createbss_hdl`, `join_cmd_hdl`, `disconnect_hdl`, `sitesurvey_cmd_hdl`, `setauth_hdl`, `setkey_hdl`, `set_stakey_hdl`, `add_ba_hdl`, `tx_beacon_hdl`, `set_ch_hdl`, and `set_chplan_hdl`.

## Control Flow

Initialization starts with `init_mlme_ext_priv()`, which resets MLME extension fields, creates timers, initializes AP-side data, derives the allowed channel set from the registry channel plan, and builds a P2P channel list. `init_hw_mlme_ext()` later programs the current channel/bandwidth into hardware.

RX management frames enter from the receive path through `mgt_dispatcher()`. It rejects non-management frames and frames not addressed to the adapter or broadcast, deduplicates retry management frames per station, picks a handler from `mlme_sta_tbl`, and routes authentication to AP or client logic depending on current firmware state. `OnBeacon()` handles scan collection, pre-auth beacon update, linked beacon consistency checks, ad-hoc peer discovery, and adaptive TSF work. `OnProbeRsp()` and `OnProbeReq()` feed scans or respond from AP/ad-hoc modes. `OnAuth()` and `OnAssocReq()` implement AP-side admission; `OnAuthClient()` and `OnAssocRsp()` advance station-side auth/assoc state and call `start_clnt_assoc()` or `report_join_res()`.

Join flow is command-driven. `join_cmd_hdl()` resets prior link state, copies the selected `wlan_bssid_ex`, parses WMM/HT IEs for channel width, validates the channel via `rtw_chk_start_clnt_join()`, sets BSSID and join hardware variables, switches channel, and calls `start_clnt_join()`. Station join waits for a matching beacon, then `start_clnt_auth()` sends auth, `OnAuthClient()` advances to `start_clnt_assoc()`, and `OnAssocRsp()` reports success or failure. `link_timer_hdl()` retries auth/assoc until configured limits expire.

Scanning starts in `sitesurvey_cmd_hdl()`. It snapshots requested SSIDs and channels, optionally sends a power-save null data frame before leaving an associated AP's channel, disables dynamic mechanisms, marks hardware as under survey, and calls `site_survey()`. `site_survey()` iterates channels, sends active probe requests where allowed, sets the survey timer for the next channel, then restores channel/bandwidth, MSR, dynamic functions, and reports survey completion.

AP and ad-hoc creation use `createbss_hdl()` and `start_create_ibss()` or AP helper calls outside this file. Beacon and probe response generation copy current network IEs, optionally hide SSID contents, patch WPS probe-response data, and submit management frames through HAL TX.

Disconnect flow goes through received deauth/disassoc handlers or `disconnect_hdl()`. Station disconnects call `receive_disconnect()` and report delete-station or join-failure events. `rtw_mlmeext_disconnect()` clears hardware BSSID, MSR, CAM entries, timers, bandwidth state, and link-detect counters.

Event reporting allocates command objects with `_Set_MLME_EVT`, fills a `C2HEvent_Header`, and enqueues them through `rtw_enqueue_cmd()`. `mlme_evt_hdl()` validates incoming event code/size and dispatches into the `wlanevents[]` callback table.

## Dependencies

This file relies on the adapter-wide Realtek driver types and helpers from `drv_types.h`, regulatory helpers from `rtw_wifi_regd.h`, Bluetooth coexistence from `hal_btcoex.h`, Linux kernel allocation/timer primitives, unaligned access helpers, and many cross-module RTL8723BS functions.

Key dependencies include HAL register access (`rtw_hal_set_hwreg`, `rtw_hal_get_hwreg`, `set_channel_bwmode`, `set_msr`, `rtw_hal_mgnt_xmit`), MLME core callbacks (`rtw_joinbss_event_prehandle`, `rtw_indicate_connect`, `rtw_indicate_disconnect`, `rtw_free_assoc_resources`), AP helpers (`init_mlme_ap_info`, `start_bss_network`, `ap_free_sta`, `associated_clients_update`, `update_beacon`), security/CAM helpers (`write_cam`, `clear_cam_entry`, `flush_all_cam_entry`, `rtw_camid_alloc`), IE parsers/builders (`rtw_get_ie`, `rtw_set_ie`, WPA/RSN/WPS parsers), and station table functions (`rtw_get_stainfo`, `rtw_alloc_stainfo`, `rtw_free_stainfo`).

## Integration Points

- Called by the receive path after management frame validation; `rtw_recv.c` invokes `mgt_dispatcher()` for management frames.
- Called by the command thread through MLME extension command handlers for opmode, join, scan, disconnect, key, channel, BA, beacon, and misc commands.
- Calls into HAL to set channel, bandwidth, BSSID, beacon state, security registers, MLME join/disconnect variables, initial gain, basic rates, and reserved power-management/media-state state.
- Publishes higher-level MLME events by enqueueing `_Set_MLME_EVT` commands, then event callbacks update `mlme_priv`, station tables, and cfg80211-visible connection state elsewhere.
- Coordinates with `rtw_pwrctrl.c` through `rtw_lps_ctrl_wk_cmd()` on connect and by issuing null-data frames used during scanning and power-save transitions.
- Coordinates with `rtw_recv.c` block-ack reorder state by enabling/disabling `recv_reorder_ctrl` entries on ADDBA/DELBA action frames.

## Risks

- The file parses many raw 802.11 IEs and fixed fields with manual pointer arithmetic. Most paths check lengths, but some action-frame and association-response parsing assumes enough bytes after subtype selection.
- Management TX builders have several early `return` paths after allocating `xmit_frame`/`xmit_buf`; some paths appear to return without freeing when malformed or oversized local state is encountered.
- State is split among `mlme_priv`, `mlme_ext_priv`, `mlme_ext_info`, station objects, timers, and hardware registers, so ordering bugs can leave firmware and host state inconsistent during failed join, scan abort, or disconnect.
- Several timers run in atomic/timer context and enqueue command objects with `GFP_ATOMIC`; allocation failure silently drops events and can strand connection progress.
- AP association logic mutates station list membership and AID state under multiple locks; failure paths must keep auth/asoc lists, AID slots, and station lifetime consistent.
- Power-save null frames, beacon update, and scan channel changes interact with connected traffic and LPS, so regressions can cause lost connectivity during scans.
- Some legacy behavior is encoded as IOT workarounds for specific APs and Wi-Fi spec modes; simplifying these branches could regress older interoperability cases.

## Test and Build Signals

- Build signal: this file is part of the Linux staging RTL8723BS driver and must compile with kernel headers that provide Realtek private driver types, WLAN constants, HAL hooks, and cfg80211 integration.
- Static checks should focus on raw IE bounds, allocation/free symmetry in management TX builders, endian-safe fixed field writes, and lock/timer context rules.
- Runtime smoke signals include successful scans, join/auth/assoc against open/WPA/WPA2 APs, AP-mode station association, deauth/disassoc handling, beacon/probe response generation, and channel-plan changes.
- Power and coexistence signals include scanning while associated, LPS connect notification after join, null-data handling before scans, and Bluetooth-coexistence-sensitive BA sizing.
- RX integration signals include management frame delivery from `rtw_recv.c`, ADDBA/DELBA negotiation enabling reorder, and 802.11w SA Query timeout behavior.
