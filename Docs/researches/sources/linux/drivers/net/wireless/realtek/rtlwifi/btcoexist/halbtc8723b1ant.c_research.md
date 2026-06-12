# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b1ant.c

## Purpose

This file implements RTL8723B one-antenna Bluetooth/Wi-Fi coexistence. Compared with the 8192E two-antenna policy, it has much heavier antenna-path, power-save, Wi-Fi-counter, multiport, and special-packet handling because Wi-Fi and BT share a single antenna path. It accepts Wi-Fi lifecycle notifications and BT info reports, then programs firmware H2C commands, PTA/coexistence tables, antenna switch registers, rate/Rx limits, and LPS/RPWM state.

## Important APIs and Data Structures

- Static state:
  - `glcoex_dm_8723b_1ant` / `coex_dm` stores antenna path state, firmware mechanisms, LPS/RPWM values, low-penalty RA, coexistence table values, backup Tx registers, algorithm/status metadata, ARP count, and error condition.
  - `glcoex_sta_8723b_1ant` / `coex_sta` stores BT-disabled/profile flags, high-priority link inference, abnormal scan state, IPS/LPS and high-priority Wi-Fi task flags, BT/Wi-Fi counters, C2H report history, retry/RSSI/extension data, scan AP count, CCK lock state, CRC counters, A2DP bitpool, cut version, and wrong-profile counters.
- Exported entry points:
  - `ex_btc8723b1ant_power_on_setting()` performs early one-antenna local/antenna setup and temporarily stops coexistence DM.
  - `ex_btc8723b1ant_init_hwconfig()` initializes TBTT/counters/PTA, PS-TDMA, antenna path, and coex table.
  - `ex_btc8723b1ant_init_coex_dm()` resets software mechanism state and queries BT info.
  - `ex_btc8723b1ant_ips_notify()`, `lps_notify()`, `scan_notify()`, `connect_notify()`, `media_status_notify()`, `special_packet_notify()`, `rf_status_notify()`, `halt_notify()`, and `pnp_notify()` handle lifecycle events.
  - `ex_btc8723b1ant_bt_info_notify()` parses BT reports and triggers the main coexistence mechanism.
  - `ex_btc8723b1ant_periodical()` polls or monitors counters and reruns policy on status changes.
  - `ex_btc8723b1ant_display_coex_info()` dumps state and key registers.
- Core helper groups:
  - Tx/Rx limiting: `halbtc8723b1ant_limited_tx()`, `halbtc8723b1ant_limited_rx()`, rate mask, ARFR, retry limit, and AMPDU max-time helpers.
  - BT/Wi-Fi monitoring: BT priority counters at `0x770/0x774`, Wi-Fi CRC/CCA counters, CCK lock detection, BT-disable detection.
  - Firmware controls: BT query `0x61`, PS-TDMA `0x60`, ignore WLAN activity `0x63`, antenna switch info `0x65`, Wi-Fi channel info `0x66`, BT auto-report `0x68`, low-penalty retry `0x69`, and grant-BT H2C `0x6e` for newer firmware.
  - Antenna/path controls: `halbtc8723b1ant_set_ant_path()` programs grant BT, WLAN_ACT, BT select control, internal/external switch routing, and board-dependent inverse settings.
  - Power-save controls: `halbtc8723b1ant_power_save_state()`, `halbtc8723b1ant_lps_rpwm()`, and PS-TDMA power-save checks.

## Control Flow

Early boot uses `ex_btc8723b1ant_power_on_setting()` to choose S0/S1 and antenna inversion based on USB/PCI/SDIO interface and board info. `ex_btc8723b1ant_init_hwconfig()` calls `halbtc8723b1ant_init_hw_config()`, which enables TBTT/counters/PTA, disables PS-TDMA, selects Wi-Fi-only or BT path for initial antenna ownership, and sets the default coex table. `ex_btc8723b1ant_init_coex_dm()` clears software mechanisms and requests BT info.

BT report processing in `ex_btc8723b1ant_bt_info_notify()` stores the raw C2H report, detects WHCK test mode, extracts retry count, RSSI, remote-name request, A2DP bitpool, BT extension data, BT Tx/Rx mask state, and profile bits. It may repair BT RF Tx/Rx mask registers, resend Wi-Fi channel info after BT reset, re-enable BT auto-report, infer missing HID/PAN profile notifications from traffic counters, update shared BT link info, classify `coex_dm->bt_status`, set BT busy state, and call `halbtc8723b1ant_run_coexist_mechanism()`.

The main run function exits for manual control, stopped DM, IPS, or WHCK test. It adjusts scan-device count when BT is busy, handles multi-link/P2P GO as a special multiport mode, applies Tx/Rx limits and low-penalty retry when BT and Wi-Fi are both active, prioritizes BT inquiry/page and HS mode, then dispatches to disconnected, scanning/associating, special-packet, or connected-Wi-Fi actions. Connected-Wi-Fi handling chooses power-save state first, then chooses TDMA/coex table behavior based on Wi-Fi busy/idle and BT status/profile mix.

PS-TDMA selection is centralized in `halbtc8723b1ant_ps_tdma()`. It computes base bytes based on TDMA type, forced LPS, Wi-Fi busy transitions, scan AP count, A2DP bitpool, slave role, and one-antenna-to-two-antenna translation types above 100, then emits H2C `0x60`. ACL-heavy cases can call `btc8723b1ant_tdma_dur_adj_for_acl()` to adjust Wi-Fi duration from BT retry counts and low-priority traffic.

Wi-Fi notifications are active policy triggers. Scan/connect start forces antenna PTA setup; scan/connect finish updates high-priority-task state and scan AP count; media connect backs up Tx registers and sends BT channel info; special packets temporarily bias toward Wi-Fi for DHCP/EAPOL/limited ARP; RF off/halt/PNP sleep hand antenna control to BT and stop coexistence DM.

## Dependencies

- The file includes `halbt_precomp.h` for kernel types, rtlwifi debug helpers, `struct btc_coexist`, notification constants, register callbacks, and common BT/Wi-Fi link structures.
- It relies on `btcoexist` callbacks for all hardware/firmware interaction: `btc_read_*`, `btc_write_*`, `btc_write_*_bitmask`, `btc_set_rf_reg`, `btc_set_bt_reg`, `btc_write_local_reg_1byte`, `btc_get`, `btc_set`, and `btc_fill_h2c`.
- Correct behavior depends on Realtek firmware command contracts, chip interface distinctions (`BTC_INTF_USB`, `BTC_INTF_PCI`, `BTC_INTF_SDIO`), board fields (`btdm_ant_pos`, `single_ant_path`), and Wi-Fi link status bit definitions.
- Debug output depends on `rtl_dbg()` and `seq_file` support.

## Integration Points

- The `ex_btc8723b1ant_*` functions are the chipset-specific callback surface for the common BT coexistence layer.
- `btc_set()` integrates with common driver state for rate masks, aggregation, LPS/RPWM, BT disabled, BT busy, Tx/Rx mask, scan-device count, Miracast-plus-BT mode, and antenna-position registry control.
- `btc_get()` integrates with current Wi-Fi state: busy, RSSI, B-mode, AP mode, connected, scan/link/roam, 4-way progress, HS operation, link-status bitmap, central channel, bandwidth, firmware version, IOT peer, MP mode, external switch, and AP count.
- H2C commands integrate with firmware for BT info polling, PS-TDMA, antenna setup, channel masks, auto-report, low-penalty retry, and grant-BT control.
- `display_coex_info()` is an important operational integration point because it reads many policy and hardware registers for diagnostics.

## Risks

- Static file-level and static local state make this policy effectively single-instance and persistent across lifecycle transitions unless explicitly reset.
- `ex_btc8723b1ant_bt_info_notify()` copies `length` bytes into 10-byte report slots without an in-function bound check. It depends on upstream report length validation.
- The antenna path helper is complex and branches on firmware version, external switch, interface, board antenna position, MP mode, init/wifi-off modes, and BT calibration state. Regression risk is high for suspend, RF-off, and wake paths.
- TDMA cases are magic-number-heavy, with many case values encoding firmware behavior. Incorrect case selection can affect both throughput and connectivity.
- BT profile inference mutates profile bits when firmware notifications look wrong, based on priority counters. This can improve real hardware behavior but risks false positives under unusual traffic.
- Some conditions appear subtle or possibly order-sensitive, such as A2DP bitpool thresholds in `halbtc8723b1ant_ps_tdma()` and ARP high-priority task suppression after repeated ARPs.
- Stop/manual/BT-disabled guards are not uniform across all public entry points; lifecycle callers must use the expected ordering.

## Test and Build Signals

- Build validation requires compiling the rtlwifi Realtek coexistence driver with RTL8723B one-antenna support and the common btcoexist headers.
- Runtime diagnostics should monitor `display_coex_info()` output: stopped/manual state, antenna position, BT status/profile/RSSI/retry, C2H report counts, LPS/RPWM, low-penalty RA, aggregation controls, rate mask, PS-TDMA bytes, coex table type, key antenna registers (`0x948`, `0x67`, `0x765`, `0x92c`, `0x930`, `0x944`), CRC/FA counters, and BT priority counters.
- Hardware scenarios to exercise include power-on interface variants, Wi-Fi-only init, IPS enter/leave, LPS, RF off/on, PNP sleep/wake, halt, scan/connect/media/special packet notifications, BT inquiry/page, HS mode, A2DP/HID/PAN/SCO combinations, multi-link/P2P GO, auto-report on/off, and BT-disabled detection.
- No local unit-test seams are present; confidence depends on kernel build, static review of command/register paths, and hardware coexistence behavior under controlled BT/Wi-Fi workloads.
