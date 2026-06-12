# Research: sources/linux/drivers/net/wireless/realtek/rtw89/coex.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f2dee4435d9e_0001: lines 1-8849
- chunk_14ade4e5794b_0002: lines 8850-11906

## Synthesized Findings

### chunk_f2dee4435d9e_0001 lines 1-8849

# Chunk Research: chunk_f2dee4435d9e_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/coex.c`
Line range: 1-8849

## Scope Summary

This chunk covers the main Realtek rtw89 Bluetooth/Wi-Fi coexistence implementation up to the beginning of debug information formatting. It defines coexistence firmware version tables, TDMA/slot policy templates, scoreboard bits, WLAN link-mode classification, BT profile parsing, firmware H2C/C2H report handling, antenna/grant/priority programming, the central coexistence decision state machine, and public notification entry points used by the rest of the driver.

The chunk is not a standalone file view: debug/show helpers continue after line 8849, and some helper macros/functions and most struct definitions live in included headers such as `coex.h`, chip-specific ops, and firmware H2C helpers.

## APIs And Entry Points

- `btc_fw_event()` handles coexistence firmware events, currently dispatching `BTF_EVNT_RPT` into `_parse_btc_report()`.
- `rtw89_btc_set_policy()` and `rtw89_btc_set_policy_v1()` are exported policy builders called through `chip->ops->btc_set_policy()` or directly by chip variants. They translate a `BTC_CXP_*` policy type into TDMA template and slot table state in `btc->dm`.
- `rtw89_coex_act1_work()`, `rtw89_coex_bt_devinfo_work()`, and `rtw89_coex_rfk_chk_work()` are delayed work callbacks that clear transient WLAN states, expire A2DP device-info latency, or handle RFK timeouts before rerunning coexistence.
- `rtw89_btc_ntfy_poweron()`, `rtw89_btc_ntfy_poweroff()`, `rtw89_btc_ntfy_init()`, `rtw89_btc_ntfy_scan_start()`, `rtw89_btc_ntfy_scan_finish()`, `rtw89_btc_ntfy_switch_band()`, `rtw89_btc_ntfy_specific_packet()`, `rtw89_btc_ntfy_role_info()`, `rtw89_btc_ntfy_radio_state()`, `rtw89_btc_ntfy_wl_rfk()`, and `rtw89_btc_ntfy_wl_sta()` are the driver-facing event API for power, scan, role, packet, radio, RFK, and traffic updates.
- `rtw89_btc_ntfy_eapol_packet_work()`, `rtw89_btc_ntfy_arp_packet_work()`, `rtw89_btc_ntfy_dhcp_packet_work()`, and `rtw89_btc_ntfy_icmp_packet_work()` bridge packet detection work items into `rtw89_btc_ntfy_specific_packet()`.
- `rtw89_btc_c2h_handle()` is the C2H entry point for firmware-originated coexistence messages. It remaps function IDs according to negotiated firmware report function version and dispatches report, BT info, scoreboard, register readback, loopback, runinfo, and BT TX-power events.
- `_show_cx_info()` starts at the end of this chunk and formats debug output for coex version/module state; the function continues past this chunk.

## Static Tables, Constants, And Local Types

- `RTW89_COEX_VERSION`, `FCXDEF_STEP`, and `BTC_E2G_LIMIT_DEF` define driver coex version, default firmware trace-step budget, and E2G slot cap.
- `t_def[]` contains TDMA template defaults indexed by `CXTD_*`, covering off, fixed, PS-fixed, auto, PS-auto, and two-slot auto modes.
- `s_def[]` contains default slot descriptors indexed by `CXST_*`, with duration, coexistence table value, and slot type.
- `cxtbl[]` is a fixed table of PTA/coexistence priority encodings used when building slot policies.
- `rtw89_btc_ver_defs[]` maps chip IDs and minimum firmware versions to per-report/per-H2C format versions, buffer sizes, max role counts, OSI/MLO support, and desired BT coex version. The default entry is selected by `RTW89_DEFAULT_BTC_VER_IDX`.
- Local packed structs define firmware TLV wrappers and versioned H2C payload layouts, including report enable control, slot table setup, monitor-register setup, and one-slot updates.
- Enums in this chunk define TDMA modes, MLME state, report-enable map IDs, BT/WL scoreboard bits, PHY maps, coexistence state maps, antenna phases, grant states, WLAN link modes, multi-role types, HID types, reset groups, policy IDs, RFK result, debug info masks, and run reasons/actions.
- `union btc_btinfo` overlays raw BT info bytes into profile/status bitfields for HFP/HID/A2DP/PAN, inquiry/page, RSSI, BLE, role-switch, active PAN/A2DP, HID slot/pair counts, bitpool, 3M rate, and sink status.

## Firmware Report And Command Flow

- `_send_fw_cmd()` is the common guarded H2C sender. It rejects zero/oversized payloads, rejects sends before WL coex init, and avoids sends while WL is in RF-off/LPS-RF-off. It updates H2C success/failure counters and uses `rtw89_fw_h2c_raw_with_hdr()`.
- `_parse_btc_report()` walks packed firmware report records with a 3-byte `type,len` header, stopping if lengths exceed the received buffer or the negotiated info buffer.
- `_chk_btc_report()` performs version-specific report validation and copy-in. It chooses the expected destination struct and length using `btc->ver` fields, updates `fwinfo.fw_subver`, sets common-info validity, records length mismatches, and updates runtime state for:
  - control reports: report-enable map, WL firmware/coex version, WL FW offload flag, grant values, BT counters, polluted counter diffs, RFK timeout, and H2C/C2H buffer mismatch checks;
  - TDMA/slot reports: sync checks against `dm->tdma_now` and `dm->slot_now`;
  - cycle-status reports: leak-AP detection, WL/BT slot drift, slot flood, cycle hang, W1/B1/E2G hang counters, and slot-request expansion for A2DP/P2P;
  - monitor-register reports: readback of BB grant mux and pre-AGC status for non-v7 monitor formats;
  - BT metadata reports: BT version, BT scan parameters, AFH maps, and BT device info.
- `_update_bt_report()` parses BT-side report payloads according to negotiated versions for BT firmware/coex version, scan windows, AFH maps, LE AFH maps, and A2DP device metadata.
- `rtw89_btc_fw_rpt_evnt_ver()` remaps legacy report type IDs when `fwevntrptl` is not version 1.
- `rtw89_btc_fw_rpt_ver()` maps higher-level report-enable requests to bit positions, with behavior dependent on firmware report-map version.
- `rtw89_btc_fw_en_rpt()` calculates the new report-enable bitmap, sends either v8-style or v1-style `SET_REPORT_EN`, and updates `fwinfo->rpt_en_map` only on successful H2C.
- `btc_fw_set_monreg()` validates chip monitor-register count against firmware format limits, builds v1/v7 monitor-register tables, sends `SET_MREG_TABLE`, and enables monitor reports.
- `rtw89_btc_fw_set_slots()` sends the full current slot table to firmware using either v7 TLV format or older counted flexible-array format.
- `_fw_set_drv_info()` dispatches driver-info H2Cs for init, role, ctrl, trx, RFK, TX power, FDDT, MLO, and OSI, selecting versioned helper functions based on `btc->ver`.

## Policy And Hardware Programming Flow

- `_set_policy()` first delegates policy construction to `chip->ops->btc_set_policy()` and then calls `_fw_set_policy()` to serialize changes to firmware.
- `_fw_set_policy()` records the action and policy in the DM step ring, resets `btc->policy_len`, appends changed TDMA and slot TLVs, toggles coex LPS control around PS-TDMA policies, sends `SET_CX_POLICY`, and commits `dm->tdma_now`/`dm->slot_now` on success.
- `_append_tdma()`, `_append_slot_v1()`, and `_append_slot_v7()` compare desired TDMA/slot state against current applied state unless `update_policy_force` is set, append only changed entries, and enforce `RTW89_BTC_POLICY_MAXLEN` for v7 slots.
- `rtw89_btc_set_policy()` is the legacy slot builder using `dm->slot.v1`; `rtw89_btc_set_policy_v1()` is the newer builder using little-endian slot helper accessors and more profile-aware table choices. Both choose cxtbl entries and slot durations for policy families `OFF`, `OFFB`, `OFFE`, `FIX`, `PFIX`, `AUTO`, `PAUTO`, `AUTO2`, and `PAUTO2`.
- `_set_gnt()` and `_set_gnt_v1()` program WLAN/BT grant states into `dm->gnt` and either immediately call MAC grant configuration or stage OSI output-source data. The v1 path also handles WLAN_ACT mux state.
- `_set_bt_plut()` programs BT polluted counters/priority lookup table per MAC/PHY, with a special `fwlrole == 8` path using `wl->pta_req_mac`.
- `_set_ant_v0()` and `_set_ant_v1()` select antenna/grant/PTA ownership behavior for power-on/init/WL-only/WL-off/2G/5G/2.5G/freerun/WL-RFK/BT-RFK phases. They skip redundant settings, BT RFK windows, and most WL RFK windows unless forced.
- `_set_ant()` selects v1 behavior for `RTL8922A`, otherwise v0.
- `_set_wl_tx_power()`, `_set_wl_rx_gain()`, `_set_bt_tx_power()`, and `_set_bt_rx_gain()` update RF coexistence limits and issue chip ops, scoreboard updates, or BT H2Cs as needed.
- `_set_rf_trx_para()` chooses RF parameter level from antenna type, link mode, BT profiles, RSSI levels, traffic direction, and FDDT state, applies WLAN/BT TX/RX gains, and toggles S1 standby through chip ops.
- `_set_btg_ctrl()` and `_set_wl_preagc_ctrl()` decide BB grant-mux and pre-AGC controls based on link mode, BT patch/enable state, profile count, TDMA state, DBCC/MLO layout, antenna type, firmware OSI support, and readback mismatch.
- `_set_wl_tx_limit()` iterates stations to apply or restore per-station TX time and retry limits when HFP/HID coexistence requires WLAN airtime limiting.
- `_set_bt_rx_agc()` and `_set_bt_rx_scan_pri()` publish BT high-LNA and scan RX priority state through scoreboard bits.
- `_wl_req_mac()` tracks which MAC/PTA source should own requests, updating OSI state or the BTC config register directly for older flows.

## State And Control Flow

- `_reset_btc_var()` clears requested state groups (`BTC_RESET_CX`, `BTINFO`, `CTRL`, `DM`, `MDINFO`), restores TDMA/slot defaults, clears policy buffers, initializes default TX limits, default RF control readbacks, default BT TX power descriptors, and version-dependent trace-step defaults.
- `_update_btc_state_map()` compresses WLAN scan/busy/linking flags plus BT inquiry/page status into coarse coexistence states such as `BTC_WSCAN_BSCAN` and `BTC_WBUSY_BNOSCAN`.
- `_check_freerun()` decides whether dedicated-antenna operation can run without TDMA arbitration, using antenna isolation, connect count, BT profile count, HID pair count, WL busy/RSSI, BT RSSI, and traffic direction.
- `_action_by_bt()` maps active BT profile combinations to action handlers for idle, HFP, HID, A2DP, sink, PAN, and combinations. It takes the freerun shortcut first.
- `_action_*()` helpers program antenna phase and policy for WL-only/init/off/freerun/BT WHQL/BT off/BT idle/specific BT profile mixes and WLAN link modes. The choice matrix changes behavior for shared versus dedicated antennas, scan/linking state, 4-way state, traffic direction, RFK, A2DP sink, PAN activity, and multi-role NOA.
- `_action_common()` runs after each policy decision to apply supporting controls: PTA request MAC, BTG/pre-AGC, TX limit, AFH info, BT RX AGC, RF TRX parameters, BT scan priority, BT version report enablement, init/radio report state, scoreboard writes, and OSI info H2Cs.
- `_run_coex()` is the central decision engine. It records the run reason, updates the state map, selects the active WLAN link mode according to `fwlrole`, observes manual/ignore/init/RF-off guards, clears transient DM flags, checks freerun, then prioritizes always-freerun, WL-only, WL-off/BT-only, init, BT-off, WHQL, WL RFK, scan/linking, and finally WLAN link mode. It stores the new `igno_bt` control bit and calls `_action_common()` on exit.
- `_update_dm_step()` stores reason/action/policy transitions in a ring buffer for later diagnostics.

## WLAN Role, MLO, DBCC, And Traffic State

- `_update_wl_info()`, `_update_wl_info_v1()`, `_update_wl_info_v2()`, `_update_wl_info_v7()`, and `_update_wl_info_v8()` convert per-port/per-link role records into firmware-version-specific role summaries and link modes.
- Older role versions classify by active `wl->link_info[]` ports, 2G/5G counts, DBCC state, role map, channel equality, and client presence on AP/GO. They downgrade AP/GO-only cases without clients to STA/no-link semantics to avoid overprotecting inactive P2P/AP roles.
- v7 adds richer channel definitions, role maps, client-count increase tracking, P2P 2G flags, BG/HE mode flags, high-5G channel flag, DBCC change accounting, and multi-role NOA classification.
- v8 uses role/link pairs (`rlink_info[role][mac]`) and supports MLO-aware link classification. `_update_wl_mlo_info()` queries MR channel-context info per HW band, derives MLO type, RF combination, path RF band, PTA request band, DBCC flags, and calls `_update_wl_link_mode()`. `_update_wl_non_mlo_info()` classifies non-MLO v8 layouts.
- `_chk_dbcc()` finds the 2G PHY, sets `dbcc_2g_phy` and PTA request band for v7/v8, and returns link mode for single-role, same-PHY two-role, or 2G+5G MCC cases.
- `_modify_role_link_mode()` adjusts v8 role mode for AP/GO without clients and derives multi-role type (`BTC_WLMROLE_*`) from role map and NOA.
- `rtw89_btc_ntfy_role_info()` builds `rtw89_btc_wl_link_info` from `rtwvif_link`, station capabilities, channel context, BSS timing, MAC address, and role state; stores it into the proper role-info array; updates role summaries; clears connection/4-way flags for relevant states; and reruns coexistence.
- `rtw89_btc_ntfy_wl_sta()` iterates stations atomically, updates per-link RSSI hysteresis, traffic level/direction, rate drop counts, DM TRX telemetry, global busy/direction/rssi summaries, and reruns coexistence on state changes.

## BT State And Scoreboard Flow

- `_read_scbd()` reads the MAC scoreboard when supported and increments BT scoreboard-read counters.
- `_write_scbd()` modifies cached WL scoreboard bits and marks them dirty; actual MAC write is performed in `_action_common()`.
- `_update_bt_scbd()` reads BT-owned scoreboard bits, updates BT enable, mailbox availability, WHQL mode, BTG type, A2DP existence, LNA constraint, RFK run/request, high-LNA RX, BT connect, and patch-code state. BT re-enable resets BT info, and status changes can trigger `_run_coex()`.
- `_update_bt_info()` parses raw BT info bytes into connection/profile state, inquiry/page/retry counters, RSSI level, BLE/RCU/HID type, relink/reinit/role-switch events, multi-link state, PAN/A2DP activity, HID slot/pair counts, A2DP bitpool/sink, 3M rate changes, and device-info work scheduling. It reruns coexistence after non-duplicate updates.
- `_update_bt_txpwr_info()` stores BT TX power descriptor reports when the expected 5-byte length is received.
- `_update_bt_rssi_level()` uses chip BT RSSI thresholds and hysteresis to derive a 0-4 BT RSSI level.
- `_set_bt_ignore_wlan_act()` sends firmware control for BT ignoring WLAN activity when BT info reports such behavior while WL is not RF-off.

## Notification Details

- Init notification resets all BTC state, marks initial control ignore, sets operating mode flags (`wl_only`, `bt_only`, RF off), runs chip RFE/init config, writes active/on/log scoreboard bits, validates PTA ownership, sends monitor-register and slot tables, sends init/control driver-info H2Cs, and runs coexistence.
- Poweroff and radio-state notifications update RF/LPS/busy state, scoreboard bits, report enablement, BT scoreboard refresh, chip init config on RF-on, TDMA instant-execute, previous RF/LPS snapshots, and rerun coexistence.
- Scan start/finish and switch-band notifications update scan status, scan PHY map, DBCC scan/real band state, firmware scan/DBCC info, TDMA instant-execute on finish, and rerun coexistence.
- Specific packet notifications set transient connecting or 4-way flags for DHCP/EAPOL, schedule `coex_act1_work` to clear them later, leave power-save mode for some packet work items, and rerun coexistence.
- RFK notification coordinates WL calibration with BT RFK request/run bits. `_chk_wl_rfk_request()` rejects WL RFK if BT RFK is active and not timed out; allowed starts set `BTC_WSCB_WLRFK`, queue a timeout work item, and rerun coexistence. `rtw89_btc_ntfy_wl_rfk()` polls the start path unless a previous timeout disables polling.

## Dependencies

- Header dependencies: `chan.h`, `coex.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `ps.h`, and `reg.h` provide most structs, enums, constants, register definitions, firmware helpers, chip ops, and debug utilities.
- Firmware helpers used here include `rtw89_fw_h2c_raw_with_hdr()`, `rtw89_fw_h2c_cxdrv_init*()`, `rtw89_fw_h2c_cxdrv_role*()`, `rtw89_fw_h2c_cxdrv_ctrl*()`, `rtw89_fw_h2c_cxdrv_trx()`, `rtw89_fw_h2c_cxdrv_rfk()`, and `rtw89_fw_h2c_cxdrv_osi_info()`.
- MAC/PHY/chip ops dependencies include scoreboard read/write, grant configuration, PTA control path, polluted-counter lookup configuration, TX time/retry control, BT/WL RF gain and power controls, BTG/pre-AGC controls, S1 standby, monitor registers, and BT RSSI conversion.
- mac80211/wiphy dependencies include station iteration, delayed work queue/cancel, RCU access to vif/link/station state, `lockdep_assert_wiphy()`, and power-save exit.
- MLO/DBCC classification depends on `rtw89_query_mr_chanctx_info()`, `rtwdev->mlo_dbcc_mode`, `rtwdev->dbcc_en`, per-vif `mac_idx`, and per-channel role data.

## Risks And Edge Cases

- Report parsing is highly version-dependent. A wrong `rtw89_btc_ver_defs[]` entry can cause length mismatches, invalid copies, disabled reports, or stale firmware state.
- `_parse_btc_report()` checks `index + 2 >= ver->info_buf` rather than only the received buffer; if `buf_len` and `ver->info_buf` diverge, validation relies on later length checks.
- Policy TLV construction for v1 slots does not show an explicit buffer-size check per appended slot in this chunk, unlike v7 slot appending.
- `_set_bt_afh_info_v1()` appears to assign `wl_afh->en/ch/bw` from zero-initialized `buf[]` rather than the computed `en/ch/bw`, and increments the channel-update counter only when `_send_fw_cmd()` returns nonzero. This may be intentional inverted semantics in surrounding code, but from this chunk it looks suspicious.
- `_set_wl_preagc_ctrl()` uses `rinfo_v7->dbcc_2g_phy` in the `role_ver == 8` branch instead of `rinfo_v8->dbcc_2g_phy`; visible chunk context suggests a likely typo unless aliased state is updated elsewhere.
- `rtw89_btc_ntfy_role_info()` sets `r.connected = MLME_LINKED` regardless of `state`, so disconnect/no-link semantics may depend on caller-side active/link teardown or later writes not visible here.
- RFK coordination can time out and set `rtwdev->is_bt_iqk_timeout`, after which start notifications skip polling and directly call `_ntfy_wl_rfk()`.
- Many state transitions assume the wiphy lock. Some public functions assert it, but others in this chunk do not, so correctness depends on caller context outside this chunk.
- Scoreboard writes are cached and flushed in `_action_common()`. Any early return from `_run_coex()` after `_write_scbd()` can delay or suppress hardware scoreboard updates unless another path flushes them.
- Shared versus dedicated antenna behavior, DBCC, MLO, firmware OSI, and report version branches create a broad state matrix with limited local validation.

## Unresolved Cross-Chunk References

- `_show_cx_info()` starts near line 8803 and continues past line 8849; later debug/show functions and public debug APIs are outside this chunk.
- String conversion helpers, debug formatters, and final version-recognition/preserve-BT-time/connection-RFK helpers listed by symbol search occur after this chunk and are not analyzed here.
- Definitions for `_slot_set()`, `_slot_set_le()`, `_slot_set_tbl()`, `_slot_set_type()`, `_slot_set_dur()`, BTC report structs, role structs, constants such as `BTC_BTINFO_*`, and many firmware enums are in `coex.h` or other headers.
- Chip-specific operations behind `rtwdev->chip->ops` are external and determine actual register writes, RFE setup, policy table helpers, RF gain/power behavior, and BT RSSI conversion.
- Firmware H2C helper implementations and C2H packet framing are external, so this chunk only shows how coexistence payloads are selected and dispatched.
- The per-file merged report must reconcile this chunk with later debug/show/report-recognition code to describe the complete `coex.c` debug interface and version-selection tail.


### chunk_14ade4e5794b_0002 lines 8850-11906

# Chunk Research: chunk_14ade4e5794b_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/coex.c`
Line range: 8850-11906

## Scope and Role

This chunk is the diagnostic and version-dispatch tail of Realtek RTW89 Bluetooth/Wi-Fi coexistence support. It formats coexistence state into a caller-provided dump buffer, decodes multiple firmware report versions, selects the driver-side BTC feature contract for the loaded firmware, and exposes two small notification helpers.

Line 8850 starts inside the end of `_show_cx_info()` from the previous chunk. The visible tail enables or disables the BT version-info firmware report, formats WL/BT firmware versions, selects module metadata layout by `ver->fcxinit`, and prints hardware/RFE/antenna coexistence information before returning.

The complete visible section then defines WL status display, BT profile/status display, enum-to-string mapping helpers, DM and firmware-report display helpers, monitored-register display helpers, summary display helpers for several BTC report-control versions, the exported `rtw89_btc_dump_info()` aggregator, `rtw89_coex_recognize_ver()`, `rtw89_btc_ntfy_preserve_bt_time()`, and `rtw89_btc_ntfy_conn_rfk()`.

## Visible APIs and Helpers

- `_show_wl_role_info()` iterates `btc->ver->max_role_num` and `RTW89_MAC_NUM`, chooses `cx.wl.rlink_info[i][j]` for `fwlrole == 8` or legacy `cx.wl.link_info[i]`, and prints active role, link, RSSI, traffic, retry, and drop details.
- `_show_wl_info()` is gated by `BTC_COEX_INFO_WL`, selects the active `link_mode` field from one of the `role_info`, `role_info_v1`, `role_info_v2`, `role_info_v7`, or `role_info_v8` layouts according to `ver->fwlrole`, prints WL status flags, and delegates per-role formatting to `_show_wl_role_info()`.
- `enum btc_bt_a2dp_type` defines local names for legacy and TWS A2DP report type values used in the BT profile formatter.
- `_show_bt_profile_info()` prints optional HFP, HID, A2DP, and PAN profile details from `btc->cx.bt.link_info`, including type-specific values, SUT power levels, and golden-RX shifts.
- `_show_bt_info()` is gated by `BTC_COEX_INFO_BT`; it prints BT enable/connect/profile/link/counter/raw-info state, conditionally requests firmware-side scan-info, TX-power, AFH-map, BLE AFH-map, and device-info reports via `rtw89_btc_fw_en_rpt()`, and decodes scan-info and TX-power data when available.
- Macro families `CASE_BTC_*` feed string conversion helpers for policy, slot, event, init mode, antenna path, POLUT, monitor-register type, and GPIO debug identifiers.
- `steps_to_str()`, `id_to_slot()`, `id_to_evt()`, `id_to_mode()`, `id_to_ant()`, `id_to_polut()`, `id_to_regtype()`, and `id_to_gdbg()` are local diagnostic conversion APIs. Unknown values return strings such as `"unknown"` or `"unknown step"`.
- `scnprintf_segment()` formats ring-buffered DM steps in fixed-width groups, and `_show_dm_step()` chooses the correct start index from `dm->dm_step.step_ov` and `step_pos`.
- `_show_dm_info()` is gated by `BTC_COEX_INFO_DM`; it prints current coexistence action, reason, antenna path, init mode, DM flags, offload mismatch, RF TRX parameters, WL TX limits, BT slot length, and BT scan-priority control.
- `_show_error()`, `_show_fbtc_tdma()`, `_show_fbtc_slots()`, `_show_fbtc_cysta_v2()`, `_show_fbtc_cysta_v3()`, `_show_fbtc_cysta_v4()`, `_show_fbtc_cysta_v5()`, `_show_fbtc_cysta_v7()`, `_show_fbtc_nullsta()`, `_show_fbtc_step_v2()`, and `_show_fbtc_step_v3()` decode individual firmware report sections into the dump buffer.
- `_show_fw_dm_msg()` is the firmware-DM-message dispatcher. It is gated by `BTC_COEX_INFO_DM`, then chooses cycle-stat and step decoders by `ver->fcxcysta` and `ver->fcxstep`.
- `_get_gnt()` reads chip-specific grant-control/status registers for RTL8852A/B, RTL8851B, RTL8852BT, and RTL8852C, filling `struct rtw89_mac_ax_coex_gnt`.
- `_show_gpio_dbg()` prints firmware GPIO debug routing when `rpt_fbtc_gpio_dbg.cinfo.valid` and the report enable map are set; it selects v7 or v1 report layout by `ver->fcxgpiodbg`.
- `_show_mreg_v1()`, `_show_mreg_v2()`, and `_show_mreg_v7()` are monitor-register/HW-status display helpers selected later by `ver->fcxmreg`.
- `_show_summary_v1()`, `_show_summary_v4()`, `_show_summary_v5()`, `_show_summary_v105()`, `_show_summary_v7()`, and `_show_summary_v8()` summarize H2C/C2H/report/mailbox/RFK/AOAC/notification counters for different firmware report-control layouts.
- `rtw89_btc_dump_info()` is the main exported dump API for this section. It increments `BTC_NCNT_SHOW_COEX_INFO`, prints FW/driver BTC feature subversion pairs, calls the visible and prior-chunk `_show_*` sections, dispatches versioned monitor-register and summary decoders, and returns the number of bytes written.
- `rtw89_coex_recognize_ver()` selects `btc->ver` from `rtw89_btc_ver_defs` by matching `chip->chip_id` and the loaded normal firmware suit version code, falling back to `RTW89_DEFAULT_BTC_VER_IDX`.
- `rtw89_btc_ntfy_preserve_bt_time()` is exported. It avoids sleeping during SER handling, returns unless A2DP exists, and otherwise sleeps for `ms * 1000` microseconds with `fsleep()`.
- `rtw89_btc_ntfy_conn_rfk()` is exported and directly updates `rtwdev->btc.cx.wl.rfk_info.con_rfk`.

## Control Flow

The diagnostic flow is buffer-append oriented. Each `_show_*` helper uses `char *p` and `end = buf + bufsz`, appends through `scnprintf(p, end - p, ...)`, and returns `p - buf` so callers can advance their own write pointer.

Most display helpers are feature-gated. WL, BT, DM, MREG, and summary sections return zero when their bit is absent from `btc->dm.coex_info_map`. Firmware-backed report decoders also return zero if the matching `rpt_* .cinfo.valid` bit is false or if feature versions do not match.

Version dispatch is pervasive. WL role display chooses between legacy per-role links and v8 per-role/per-MLD-link records. WL mode display chooses one of five role-info layouts. BT scan display chooses `scan_info_v1` for `fcxbtscan == 1` and `scan_info_v2` for `fcxbtscan == 2`. Cycle statistics choose v2/v3/v4/v5/v7 by `ver->fcxcysta`; step reporting chooses v2/v3 by `ver->fcxstep`; MREG reporting chooses v1/v2/v7 by `ver->fcxmreg`; summary reporting chooses v1/v4/v5/v105/v7/v8 by `ver->fcxbtcrpt`.

Some display paths have side effects beyond formatting. `_show_bt_info()` enables or disables several firmware report streams depending on missing or relevant data. `_show_summary_v1()` and `_show_summary_v4()` update `bt->rfk_info.map.timeout` from BT RFK timeout counters and mirror that into `dm->error.map.wl_rfk_timeout`. `_show_mreg_v1()` and `_show_mreg_v2()` call `_get_gnt()` and `rtw89_mac_get_ctrl_path()`, while `_show_mreg_v7()` reads the control path but uses cached `dm->gnt` values.

Cycle-stat decoders reconstruct ring-buffered cycle history. The v2-v5 helpers compute a half-sized slot-pair ring from `BTC_CYCLE_SLOT_MAX / 2`, derive `c_begin` and `c_end` from the reported cycle count, and print recent BT/WL slot durations. v7 uses similar ring logic but adds WL RX error ratio and optional A2DP transaction details.

Step decoders reconstruct firmware trace rings differently by version. `_show_fbtc_step_v2()` walks from `pos_old` to `pos_new`, handles wraparound in a small state machine, and uses either a fixed `trace_step` for fcxctrl 1/7 or `btc->ctrl.ctrl.trace_step`. `_show_fbtc_step_v3()` first checks whether the firmware step report is enabled in `pfwinfo->rpt_en_map`, then reconstructs the newest `FCXDEF_STEP` entries from a monotonically increasing counter.

`rtw89_btc_dump_info()` is the visible top-level orchestration point. It emits feature compatibility status first, then calls CX, WL, BT, DM, FW-DM, monitor-register, GPIO-debug, and summary sections in a fixed order. Its output depends strongly on the current `btc->ver` selected by `rtw89_coex_recognize_ver()` and on the current firmware report validity flags populated earlier in the file.

## State and Data Model

The central state object is `rtwdev->btc`. This chunk reads and occasionally mutates `btc->cx`, `btc->dm`, `btc->fwinfo`, `btc->ctrl`, `btc->mdinfo`, `btc->ver`, `btc->policy_type`, `btc->lps`, `btc->bt_req_len`, `btc->manual_ctrl`, `btc->ant_type`, and `btc->hubmsg_cnt`.

WL state comes from `btc->cx.wl`: status bitfields, scan info, AFH channel map, role-info versioned layouts, active link records, scoreboard value, RFK info, firmware version info, PTA request MAC, and BT POLUT type per MAC.

BT state comes from `btc->cx.bt`: enable state, BTG type, ignore-WL flag, mailbox availability, RFK state, raw BT info bytes, scan-info reports, BT firmware version info, run-patch-code state, and `link_info` profile descriptors, counters, AFH maps, power-level descriptions, RSSI, role, and activity flags.

DM state drives both behavior and display: `coex_info_map` gates sections, `run_reason` and `run_action` name the last coexistence decision, `dm_step` stores the driver-side action history, `tdma_now` and `slot_now` describe active coexistence schedules, `rf_trx_para` stores RF adjustment levels, `wl_tx_limit` stores TX-limit policy, `cnt_dm` and `cnt_notify` are local counters, and `error` stores driver-visible error state.

Firmware report data is stored under `btc->fwinfo` in versioned unions: `rpt_ctrl`, `rpt_fbtc_tdma`, `rpt_fbtc_cysta`, `rpt_fbtc_nullsta`, `rpt_fbtc_step`, `rpt_fbtc_gpio_dbg`, and `rpt_fbtc_mregval`. The chunk relies heavily on `le16_to_cpu()` and `le32_to_cpu()` because these report structures carry little-endian firmware data.

Hardware access state is mixed with cached state. `_get_gnt()` reads LTE/MAC grant registers directly for older chip families and RTL8852C, while `_show_mreg_v7()` uses `dm->gnt`. Monitor-register value reports are indexed against `rtwdev->chip->mon_reg[i]`, and version selection depends on `rtwdev->chip->chip_id` plus firmware suit version.

## Dependencies

- Kernel formatting and utility APIs: `scnprintf()`, `FIELD_GET()`, `GENMASK()`, `BIT()`, `ARRAY_SIZE()`, `le16_to_cpu()`, `le32_to_cpu()`, `test_bit()`, and `fsleep()`.
- RTW89 core types and constants: `struct rtw89_dev`, `struct rtw89_btc`, versioned BTC report structures, `RTW89_PHY_0`, `RTW89_PHY_1`, `RTW89_MAC_NUM`, `MLME_NO_LINK`, `RTW89_TFC_UL`, `RTW89_FLAG_SER_HANDLING`, and chip IDs such as `RTL8852A`, `RTL8852B`, `RTL8851B`, `RTL8852BT`, and `RTL8852C`.
- BTC report and counter constants: `BTC_COEX_INFO_*`, `RPT_EN_*`, `BTF_EVNT_*`, `BTFRE_EXCEPTION`, `BTC_BCNT_*`, `BTC_WCNT_*`, `BTC_NCNT_*`, `BTC_DCNT_*`, `BTC_CYCLE_SLOT_MAX`, `FCXDEF_STEP`, `CXST_MAX`, `CXSTEP_*`, `CXBCN_*`, `CXT_*`, `CXSCAN_*`, and scan profile indices.
- Prior helpers in this file: `_show_cx_info()` begins before the chunk and is completed at lines 8850-8892; `id_to_mlme_state()` and `id_to_linkmode()` are defined earlier; `rtw89_btc_fw_en_rpt()` and `rtw89_btc_fw_rpt_ver()` are also earlier dependencies.
- Firmware and MAC helpers outside this chunk: `rtw89_fw_suit_get()`, `RTW89_FW_SUIT_VER_CODE()`, `rtw89_debug()`, `rtw89_mac_read_lte()`, `rtw89_read32()`, and `rtw89_mac_get_ctrl_path()`.
- Hardware register symbols and bit masks: `R_AX_LTE_SW_CFG_1`, `R_AX_GNT_VAL`, `R_AX_GNT_SW_CTRL`, `R_AX_GNT_VAL_V1`, and associated `B_AX_GNT_*` fields.
- Global version table data: `rtw89_btc_ver_defs` and `RTW89_DEFAULT_BTC_VER_IDX`, which define the feature-version values used by every dispatcher in this chunk.

## Risks and Invariants

- Buffer accounting assumes `end - p` remains a sane positive `size_t`. As with many kernel dump helpers, if cumulative `scnprintf()` results are allowed to advance `p` beyond `end`, later `end - p` can underflow. Correctness depends on callers passing a large enough dump buffer and `scnprintf()` returning bounded counts as expected.
- Display code has side effects. Calling `rtw89_btc_dump_info()` is not purely observational because `_show_bt_info()` toggles firmware report subscriptions and summary v1/v4 can update RFK timeout/error state.
- Version fields must match firmware report layouts. A wrong `btc->ver` selection can read the wrong union member, use the wrong endian/field width, or misinterpret counters. `rtw89_coex_recognize_ver()` therefore becomes a critical prerequisite for this diagnostic tail.
- Several loops trust firmware-provided counts. `_show_mreg_v1()`, `_show_mreg_v2()`, and `_show_mreg_v7()` iterate to `pmreg->reg_num` and index `chip->mon_reg[i]` plus `mreg_val[i]`; safety depends on report parsing or firmware contracts keeping `reg_num` within the allocated arrays.
- `_show_wl_role_info()` loops over `RTW89_MAC_NUM` even when `fwlrole != 8`, repeatedly selecting the same `link_info[i]`. This may intentionally reuse a common loop shape, but it risks duplicated legacy role output unless other state or constants make the inner loop harmless.
- `plink->client_cnt - 1` is printed without an explicit zero guard. If firmware/driver state ever exposes an active role with zero clients, the unsigned decrement can display a wrapped value.
- `_show_fbtc_step_v3()` appears to format `diff_t` with a `%02d` placeholder but passes only the slot/event string argument after the ternary expression. If this source is compiled as-is, this is a varargs format mismatch risk in a diagnostic path.
- Some v7 cycle-stat fields use names such as `leak_slot.tamx`; this may be an intentional struct field name, but it is close enough to `tmax` that cross-checking the struct definition is warranted.
- Summary v7/v8 validity checks treat `wl->status.map.lps != BTC_LPS_RF_OFF` differently from v1/v4/v5/v105 checks that require `!wl->status.map.lps`. This may be intentional for newer LPS states, but it is a version-specific invariant.
- `rtw89_btc_ntfy_preserve_bt_time()` multiplies caller-provided `ms` by 1000 in a `u32` expression before passing to `fsleep()`. Very large `ms` values could wrap; intended callers likely pass small coexistence-preservation delays.
- The report contains mixed newline styles (`\n` and `\n\r`). This is visible throughout diagnostics and may matter to tools that parse the dump text.

## Unresolved Cross-Chunk References

- The start of `_show_cx_info()` is before line 8850; earlier lines are needed to document all CX-status fields, local variables, and the initial gating for the partial function tail visible here.
- `id_to_mlme_state()`, `id_to_linkmode()`, `_send_fw_cmd()`, `rtw89_btc_fw_en_rpt()`, `rtw89_btc_fw_rpt_ver()`, report parsing, and all state-population paths are earlier in `coex.c`.
- The definitions of `struct rtw89_btc_ver`, all versioned report structures, counters, report IDs, and policy/action constants are outside this chunk in RTW89 coexistence headers and earlier source sections.
- The producer side for `btc->fwinfo.rpt_*` data is outside this range. Understanding when `cinfo.valid`, `req_fver`, `len_mismch`, `fver_mismch`, and `err[]` are set requires the C2H/report parsing code before this chunk.
- The callers of `rtw89_btc_dump_info()`, `rtw89_coex_recognize_ver()`, and the two exported notifier helpers are outside this chunk. Those callers define locking context, buffer size, sleepability, and whether diagnostic side effects are acceptable.
- Chip-specific monitor-register table lengths and grant-source semantics are not visible here; they are required to prove that MREG loops and grant display paths are bounded for every supported chip.

