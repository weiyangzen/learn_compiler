# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/wifi.h

## Purpose

`wifi.h` is the central shared header for the older `rtlwifi` Realtek mac80211 driver family. It defines the common constants, enums, register access wrappers, private driver state, HAL and bus operation tables, power-save state, PHY/rate/security structures, firmware command identifiers, C2H parsing helpers, and Bluetooth coexistence interfaces used by chip-specific and bus-specific `rtlwifi` code.

The file is not an implementation unit; it is a contract layer. Most other `rtlwifi` modules include it to agree on object layout and callback signatures for `struct rtl_priv`, `struct rtl_hal_cfg`, `struct rtl_hal_ops`, `struct rtl_intf_ops`, and the many hardware state blocks embedded inside `struct rtl_priv`.

## Important APIs and Data Structures

- Firmware and C2H definitions include `enum rtl8192c_h2c_cmd`, `enum rtl_c2h_evt_v1`, `enum rtl_c2h_evt_v2`, `GET_C2H_CMD_ID`, `GET_C2H_SEQ`, `GET_C2H_DATA_PTR`, and TX report extraction macros. These standardize firmware command and event interpretation.
- Hardware capability and classification enums include `enum hardware_type`, `enum radio_path`, `enum rf_type`, `enum rtl_desc_rate`, `enum wireless_mode`, `enum band_type`, and `enum rt_enc_alg`.
- `struct rtlwifi_firmware_header` describes the Realtek firmware header fields consumed before firmware upload.
- `struct rtl_phy` stores PHY/RF programming state: channel, bandwidth, RF path enablement, IQK/LCK state, power tracking backups, power-by-rate tables, and per-regulation transmit power limits.
- `struct rtl_mac` stores mac80211-facing state: current vif, bands, opmode, BSSID, channel/HT/VHT capabilities, scan/link flags, EDCA parameters, beacon state, and counters.
- `struct rtl_hal` stores chip identity, firmware state, H2C mailbox state, interface type, dual-MAC mode, WoWLAN firmware, and power-management firmware fields.
- `struct rtl_security`, `struct rtl_efuse`, `struct rtl_ps_ctl`, `struct rtl_stats`, `struct rtl_tcb_desc`, and `struct rtl_tx_report` cover security keys, EEPROM/efuse contents, power save, RX status, TX control blocks, and firmware TX reports.
- `struct rtl_hal_ops` is the major chip HAL callback table. It covers init, interrupt handling, descriptors, rate tables, RF/BB access, calibration, firmware H2C, BT coexistence hooks, WoWLAN patterns, and C2H handling.
- `struct rtl_intf_ops` abstracts PCI/USB transport operations such as adapter start/stop, TX, flushing, ring reset, ASPM, and wait queue insertion.
- `struct rtl_priv` is the root per-device private state embedded in `ieee80211_hw->priv`. It aggregates locks, work items, MAC/HAL/PHY/DM/efuse/security/power-save state, ops pointers, debug state, coexistence state, and a trailing bus-specific private area.
- Inline register APIs such as `rtl_read_byte`, `rtl_read_word`, `rtl_read_dword`, `rtl_write_byte`, `rtl_write_word`, `rtl_write_dword`, `rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_get_rfreg`, and `rtl_set_rfreg` route generic code through `rtl_io` or `rtl_hal_ops`.

## Control Flow

The header enables a callback-driven control flow:

1. Bus code allocates `struct rtl_priv` behind `struct ieee80211_hw` and fills `rtl_priv->io`, `rtl_priv->intf_ops`, and `rtl_priv->cfg`.
2. Generic mac80211 paths call into HAL callbacks through `rtl_hal_cfg->ops`; chip-specific files implement those callbacks.
3. Register and RF helpers route through callback pointers, so callers can use common inline helpers without knowing whether the device is PCI or USB.
4. Firmware command and C2H paths share the H2C/C2H IDs and extraction macros from this header, while actual handling is provided by chip-specific callbacks such as `fill_h2c_cmd`, `c2h_command_handle`, and `c2h_ra_report_handler`.
5. Power-save and coexistence transitions mutate embedded state blocks (`rtl_ps_ctl`, `bt_coexist_info`, `rtl_btc_ops`) and then call callback hooks where chip-specific hardware programming is needed.

There is no top-level executable flow in the file, but the object graph established here is the backbone used by the rest of the `rtlwifi` driver.

## Dependencies

- Linux kernel headers: scheduler, firmware loading, Ethernet helpers, vmalloc, USB, completion, bitfield helpers, and mac80211.
- Local dependency: `debug.h`.
- mac80211 types are pervasive: `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_sta`, `struct ieee80211_supported_band`, `struct ieee80211_rx_status`, and `struct ieee80211_tx_info`.
- Kernel primitives used in structure layouts include `mutex`, `spinlock_t`, `timer_list`, `tasklet_struct`, `work_struct`, `delayed_work`, `completion`, `list_head`, `sk_buff`, `sk_buff_head`, `atomic_t`, and `seq_file`.
- Hardware access depends on function pointers populated elsewhere; this header assumes those callbacks are valid before inline accessors are used.

## Integration Points

- `rtl_priv(hw)` and related macros are the primary bridge from mac80211 callbacks to driver private state.
- `rtl_hal_cfg` connects each supported chip to a named firmware, HAL ops table, module parameters, USB interface configuration, and register variable map.
- `rtl_hal_ops` is the chip integration surface; adding or changing chip behavior generally requires matching this callback contract.
- `rtl_intf_ops` is the transport integration surface for PCI/USB-specific logic.
- `bt_coexist_info` and `rtl_btc_ops` provide an older `rtlwifi` coexistence abstraction distinct from the newer `rtw88` coexistence implementation.
- WoWLAN fields in `rtl_hal`, `rtl_ps_ctl`, `rtl_wow_pattern`, and the optional `wiphy_wowlan_support` member integrate suspend/resume and wake pattern support.

## Risks

- This file defines large shared structs; layout changes can break many chip and bus modules at once.
- Inline helpers have little defensive checking. If `rtlpriv->io` or `rtlpriv->cfg->ops` callbacks are uninitialized, callers can crash.
- Several macros parse byte buffers directly and assume the caller has already validated length and alignment.
- Many fixed-size arrays depend on matching channel, RF path, rate, and regulation constants. Changing constants without auditing array users risks out-of-bounds access or incorrect power tables.
- State is split across many embedded structs and work items, so concurrency discipline depends on external callers using the documented locks consistently.
- The header contains duplicated mask definitions near the top; while harmless for equal values, duplicate macro blocks increase maintenance risk.

## Test and Build Signals

- As a header, it is validated primarily by compiling all `rtlwifi` chip and bus modules that include it.
- Strong build signals include `W=1` kernel builds for callback signature mismatches, missing struct members, and enum/macro conflicts.
- Runtime signals include successful firmware loading, mac80211 registration, scan/connect, suspend/resume, RF calibration, encrypted traffic, and C2H handling on representative PCI and USB devices.
- Coexistence and power-save changes need runtime coverage because the file's shared state feeds delayed work, firmware H2C commands, and BT coexistence callbacks.

