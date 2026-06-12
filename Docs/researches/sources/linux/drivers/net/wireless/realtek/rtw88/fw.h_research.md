# Research: sources/linux/drivers/net/wireless/realtek/rtw88/fw.h

## Purpose
`fw.h` is the firmware protocol contract for rtw88. It defines firmware binary headers, C2H command IDs and payload structures, H2C command IDs and bitfield setters, reserved-page packet types, WoW/NLO/scan structures, feature flags, and the public firmware API surface.

## Important APIs/Data Structures
- Firmware metadata: `struct rtw_fw_hdr`, `struct rtw_fw_hdr_legacy`, `FW_HDR_SIZE`, checksum sizes, and version helper macros.
- C2H: `enum rtw_c2h_cmd_id`, `enum rtw_c2h_cmd_id_ext`, `struct rtw_c2h_cmd`, `struct rtw_c2h_ra_rpt`, `struct rtw_c2h_adaptivity`, and payload extraction macros.
- H2C: `struct rtw_h2c_register`, `struct rtw_h2c_cmd`, packet header setters, command IDs, and many `SET_*` macros for firmware command payload fields.
- Feature flags: `enum rtw_fw_feature`, `enum rtw_fw_feature_ext`, plus `rtw_fw_feature_check()` and `rtw_fw_feature_ext_check()`.
- Reserved/offload structures: `struct rtw_rsvd_page`, `struct rtw_nlo_info_hdr`, WoW keep-alive/disconnect parameters, `struct rtw_ch_switch_option`, channel/scan enums, and scan report codes.
- Prototypes expose firmware debug, C2H, H2C, reserved-page, WoW, scan, adaptivity, and FIFO dump functions implemented in `fw.c`.

## Control Flow
The header contains inline helpers rather than full control flow. `get_c2h_from_skb()` recovers the C2H pointer from an skb using the stored packet offset. Feature-check helpers test negotiated firmware capability bits. `rtw_h2c_pkt_set_header()` stamps the standard packet-category, command ID, and subcommand fields before callers fill command-specific data.

## Dependencies
The header depends on kernel bitfield helpers (`GENMASK`, `BIT`, `le32p_replace_bits`, `u8p_replace_bits`, `le32_get_bits`) and driver/mac80211 types such as `struct rtw_dev`, `struct rtw_vif`, `struct rtw_sta_info`, `struct sk_buff`, and `struct ieee80211_vif`. It also shares FIFO and reserved-page concepts with `mac.h`.

## Integration Points
`fw.c` is the primary implementation consumer. `mac80211.c` uses these prototypes for association, key, scan, beacon, and WoW flows. `mac.c` downloads firmware and initializes H2C FIFO state used by these commands. `debug.c` uses firmware debug/H2C/dump entry points.

## Risks
The H2C/C2H macros encode hardware ABI details directly into bit offsets. Any mismatch between command IDs, payload lengths, endian assumptions, or feature bits and the firmware image can break firmware communication. `struct rtw_rsvd_page` owns list links and skb pointers, so lifetime rules must be respected by reserved-page builders/removers.

## Test/Build Signals
Build signals are type compatibility across all firmware call sites and successful compilation of packed structures and bitfield macros. Runtime validation includes firmware feature bits gating optional paths correctly, H2C packets accepted by firmware, C2H reports decoded correctly, and reserved-page locations matching firmware behavior.
