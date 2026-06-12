# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/ioctl.h

## Purpose

`ioctl.h` defines driver-facing configuration, query, debug, and operation data structures for mwifiex. Despite the name, these structures are used as internal driver request/response shapes for scan configuration, AP setup, security keys, power management, debug dumps, register access, custom IEs, event subscriptions, wake filters, coalescing, and TDLS operations.

There is no executable code in this file; it is a shared data contract between cfg80211-facing code, command preparation code, debug paths, and firmware command builders.

## Important APIs/Data Structures

- Scan and identity structures: `struct mwifiex_user_scan`, `struct mwifiex_chan_freq`, and `struct mwifiex_ssid_bssid`.
- Multicast configuration: mode constants `MWIFIEX_PROMISC_MODE`, `MWIFIEX_MULTICAST_MODE`, `MWIFIEX_ALL_MULTI_MODE`, and `struct mwifiex_multicast_list`.
- Band constants: `BAND_B`, `BAND_G`, `BAND_A`, `BAND_GN`, `BAND_AN`, and `BAND_AAC`.
- AP/uAP configuration: `struct mwifiex_uap_bss_param` groups SSID, channel/band, thresholds, retry limits, auth/protocol/key management, WPA/WEP config, HT/VHT caps, rates, WMM info, timers, power constraint, and MAC address.
- Statistics and versioning: `struct mwifiex_ds_get_stats`, `struct mwifiex_ver_ext`, and `struct mwifiex_bss_info`.
- Debug aggregation: `struct mwifiex_debug_info` snapshots command/event history, TX/RX BA tables, TDLS peers, power state, pending flags, timeout counters, and SDIO multi-port state.
- Security/key material: `struct mwifiex_ds_encrypt_key`, `struct wpa_param`, `struct wep_key`, key index constants, and packet-number fields.
- Power management: `struct mwifiex_power_cfg`, `struct mwifiex_ds_hs_cfg`, `struct mwifiex_ds_auto_ds`, `struct mwifiex_ds_pm_cfg`, and wakeup reason structures.
- 11n/11ac and antenna settings: `struct mwifiex_11ac_vht_cfg`, `struct mwifiex_ds_11n_tx_cfg`, `struct mwifiex_ds_11n_amsdu_aggr_ctrl`, and `struct mwifiex_ds_ant_cfg`.
- Register/memory/EEPROM access: `struct mwifiex_ds_reg_rw`, `struct mwifiex_ds_read_eeprom`, and `struct mwifiex_ds_mem_rw`.
- Misc/custom IE support: `IEEE_MAX_IE_SIZE`, `MWIFIEX_IE_HDR_SIZE`, `struct mwifiex_ds_misc_gen_ie`, and vendor-specific IE masks.
- Event/wake filtering: RSSI subscription structures, MEF filter structures, coalescing rule structures, and `struct mwifiex_ds_tdls_oper`.

## Control Flow

There is no direct runtime flow. The structural flow is:

1. External/user-oriented request concepts are represented as C structs.
2. Higher-level cfg80211 or debug code fills these structures.
3. Command-building code translates them into firmware structures from `fw.h`.
4. Response/debug code fills result structures for reporting state back to callers.

Several structures contain unions or pointers, so ownership and interpretation are determined by the calling command path rather than by this header.

## Dependencies

- Depends on kernel and wireless types brought in by including headers: `u8/u16/u32`, `ETH_ALEN`, `WLAN_*`, `NL80211_*`, `cfg80211_ssid`, `station_parameters`, `ieee80211_ht_cap`, and `ieee80211_vht_cap`.
- Uses mwifiex firmware/driver types such as `struct mwifiex_ie`, `struct mwifiex_types_wmm_info`, BA stream limits, TDLS peer limits, and `MAX_NUM_TID`.
- `MWIFIEX_IE_HDR_SIZE` depends on `struct mwifiex_ie` from `fw.h`, so include order through `main.h` matters for consumers.

## Integration Points

- `main.c` uses `struct mwifiex_multicast_list` in multicast netdev handling and `struct mwifiex_debug_info` in driver dump generation.
- `ie.c` uses `IEEE_MAX_IE_SIZE`, `MWIFIEX_IE_HDR_SIZE`, and vendor-specific IE mask constants to build AP custom IE payloads.
- AP configuration code outside this subset uses `struct mwifiex_uap_bss_param` to translate cfg80211 AP settings into `HostCmd_CMD_UAP_SYS_CONFIG`.
- Power-save command handlers use `mwifiex_ds_pm_cfg`, host sleep config, auto deep sleep config, and wakeup reason structures.
- Debugfs/ethtool-style diagnostic paths use the debug, stats, register, memory, and EEPROM structures.
- TDLS code uses `struct mwifiex_ds_tdls_oper` and TDLS rate/QoS constants.

## Risks

- `struct mwifiex_user_scan` uses a one-byte trailing buffer pattern, so callers must allocate enough memory for variable scan config.
- Pointer members such as `mef_entry`, `ssid_list`, TDLS capability pointers, and station parameters require clear ownership outside the struct definitions.
- Size constants are protocol-sensitive. Raising IE, command, or filter limits without corresponding firmware support can create rejected commands or buffer overflows.
- `MWIFIEX_IE_HDR_SIZE` relies on subtracting `IEEE_MAX_IE_SIZE` from `sizeof(struct mwifiex_ie)`; changes to `struct mwifiex_ie` layout affect IE parsing.
- Debug structures aggregate arrays with fixed maxima; producers must cap counts before copying.
- Security fields combine booleans, bitmaps, lengths, and raw key buffers. Incorrect length validation can leak memory contents or build invalid key commands.

## Test/Build Signals

- Build signals include successful inclusion from `main.h`, `fw.h` users, and command/debug modules without incomplete-type or redefinition errors.
- AP mode tests should validate `mwifiex_uap_bss_param` translation for open, WEP, WPA/WPA2, SAE, HT, VHT, and WMM cases.
- Debug dump tests should check that `mwifiex_debug_info` population does not overrun fixed arrays.
- Multicast tests should cover promiscuous, all-multicast, and bounded multicast-list modes.
- Power tests should cover host sleep, auto deep sleep, wakeup reason retrieval, and coalescing/MEF filter programming.
