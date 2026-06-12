# Research: sources/linux/drivers/net/wireless/realtek/rtw89/coex.h

## Purpose

`coex.h` is the Bluetooth/Wi-Fi coexistence interface for the Realtek `rtw89` driver. It defines coexistence constants, state enums, packet/event identifiers, register/mask helpers, public notification entry points, and small inline helpers used by the core driver and coexistence implementation to describe WLAN state to the BTC layer and to encode coexistence slot tables.

The file is a contract header rather than an implementation file. It centralizes the names and encodings that let WLAN power, scan, role, RF calibration, packet, and firmware C2H/H2C paths interact with Bluetooth coexistence logic.

## Important APIs and Data Structures

- `BTC_H2C_MAXLEN`, `BTC_TLV_SLOT_ID_LEN_V7`, and `BTC_SLOT_REQ_TH` define firmware command and slot request limits.
- `enum btc_mode` describes major coexistence modes: normal, WLAN-only, BT-only, WLAN-off.
- `enum btc_wl_rfk_type` and `enum btc_wl_rfk_state` classify RF calibration notifications such as IQK, LCK, DPK, TSSI, CHLK, start/stop, and one-shot phases.
- `enum btc_pkt_type` identifies special packet classes that affect coexistence policy: DHCP, ARP, EAPOL, EAPOL end, and ICMP.
- `enum btc_role_state`, `enum btc_rfctrl`, and `enum btc_lps_state` describe role transitions, WLAN radio control state, and low-power state.
- Register constants such as `R_BTC_BB_BTG_RX`, `R_BTC_BB_PRE_AGC_S1`, `R_BTC_ZB_COEX_TBL_0`, and related bit masks define hardware access points for BTG, pre-AGC, and Zigbee coexistence tables.
- `enum btc_wa_type`, `enum btc_3cx_type`, and `enum btc_chip_feature` encode workaround bits, third coexistence technologies, and chip feature flags including PTA control, WLAN active mux, new BB API flow, MLO support, and H2C macro support.
- `enum btc_wl_mode`, `enum btc_mlo_rf_combin`, and `enum btc_wl_gpio_debug` provide mode and debug signal identifiers shared with coexistence diagnostics.
- Public APIs include `rtw89_btc_ntfy_poweron()`, `rtw89_btc_ntfy_poweroff()`, `rtw89_btc_ntfy_init()`, scan notifications, switch-band notification, special-packet notification, role info notification, radio-state notification, RFK notification, station update notification, C2H handler, debug dump, scheduled coexistence workers, policy setters, version recognition, BT time preservation, and connection RFK notification.
- Inline helpers:
  - `rtw89_btc_phymap()` encodes RF path, PHY index, and band into one `u8` using `BTC_RFK_PATH_MAP`, `BTC_RFK_PHY_MAP`, and `BTC_RFK_BAND_MAP`.
  - `rtw89_btc_path_phymap()` is the single-RF-path wrapper.
  - `rtw89_coex_query_bt_req_len()` returns the current BT request length from `rtwdev->btc.bt_req_len`.
  - `rtw89_get_antpath_type()` packs a PHY map and antenna path type.
  - `_slot_set_le()`, `_slot_set()`, `_slot_set_dur()`, `_slot_set_type()`, and `_slot_set_tbl()` write coexistence slot duration/table/type fields for firmware slot table versions 1 and 7.

## Control Flow

This header defines control flow entry points rather than owning runtime sequencing. The normal flow is:

1. Core driver code detects state changes such as power on/off, scan start/finish, band switch, station association, RF calibration, low-power transitions, or special TX packets.
2. The core driver calls one of the `rtw89_btc_ntfy_*()` APIs declared here.
3. The coexistence implementation updates `struct rtw89_btc` state, queues one of the declared wiphy works, sends H2C commands, or adjusts policy.
4. Firmware or hardware events come back through `rtw89_btc_c2h_handle()`.
5. Policy/slot programming uses the slot inline helpers to write version-dependent slot layout fields in little-endian format.

The slot helpers branch on `btc->ver->fcxslots`. Slot version 1 stores `dur`, `cxtbl`, then `cxtype` in `btc->dm.slot.v1[sid]`; slot version 7 stores `dur`, `cxtype`, then `cxtbl` in `btc->dm.slot.v7[sid]`. Unknown slot versions are silently ignored by these helpers.

## Dependencies

- Includes `core.h`, so every declaration is coupled to core driver structures such as `struct rtw89_dev`, `struct rtw89_btc`, `struct rtw89_vif_link`, `struct rtw89_sta_link`, and channel helpers.
- Uses Linux kernel bit helpers and endian conversion through macros/types visible from included driver/kernel headers: `BIT`, `GENMASK`, `FIELD_PREP`, `cpu_to_le16`, `cpu_to_le32`, `__le16`, and `__le32`.
- Uses mac80211/wiphy work types for notification workers: `struct wiphy` and `struct wiphy_work`.
- Depends on channel context lookup through `rtw89_chan_get()` in `rtw89_btc_phymap()`.

## Integration Points

- `core.c` includes this header and calls coexistence notifications for band changes, TX special packets, station/link state changes, scan start/complete, periodic traffic updates, power start/stop, and BTC event handling.
- Firmware integration occurs through C2H/H2C-facing declarations such as `rtw89_btc_c2h_handle()`, `rtw89_btc_set_policy()`, `rtw89_btc_set_policy_v1()`, and the coex work functions.
- RF calibration integration is represented by `rtw89_btc_ntfy_wl_rfk()`, `rtw89_btc_ntfy_conn_rfk()`, and the RFK PHY map helpers.
- Debug and diagnostics integrate through `rtw89_btc_dump_info()` and `enum btc_wl_gpio_debug`.
- MLO support is visible in `BTC_FEAT_MLO_SUPPORT`, `enum btc_mlo_rf_combin`, and PHY-map encodings that include PHY and band fields.

## Risks

- The inline slot setters perform no bounds checking on `sid`; callers must guarantee a valid slot index for the selected firmware slot layout.
- Unsupported `btc->ver->fcxslots` values cause slot writes to be skipped without an error path, which can hide firmware-version mismatches.
- `rtw89_btc_phymap()` assumes `rtw89_chan_get()` returns a valid channel and that the band value fits `BTC_RFK_BAND_MAP`.
- `BTC_RSSI_HIGH()`, `BTC_RSSI_LOW()`, and `BTC_RSSI_CHANGE()` classify only the explicit enum states; new RSSI states would need updates or would be treated as false.
- Register addresses and masks are chip-sensitive. Incorrect reuse across chip generations can corrupt coexistence, BTG, pre-AGC, or Zigbee-related control.

## Test and Build Signals

- Build validation should catch missing prototypes, type mismatches, enum name drift, and invalid inline helper dependencies through any kernel build that compiles `rtw89` files including `coex.h`.
- Runtime signals are primarily coexistence behavior and debug output: scan/association coexistence stability, BT audio/traffic behavior during WLAN activity, RFK transitions, and `rtw89_btc_dump_info()` content.
- Firmware-version coverage should exercise both `fcxslots == 1` and `fcxslots == 7` slot table paths.
- Special packet notification behavior can be observed indirectly from EAPOL/ARP/DHCP/ICMP coexistence notifications and BT request slot changes.
