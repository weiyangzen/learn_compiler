# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_ieee80211.c

## Purpose

`rtw_ieee80211.c` implements IEEE 802.11 information-element, rate, security, WPS, beacon, MAC-address, and action-frame utility logic for the RTL8723BS core. It provides the parsing and construction helpers used by scan result processing, join request construction, security selection, AP/IBSS IE generation, and rate reporting.

## Important APIs and Data Structures

- Global OUI and suite arrays describe WPA and RSN AKM/cipher selectors.
- Static rate tables `WIFI_CCKRATES` and `WIFI_OFDMRATES` drive supported-rate generation.
- IE helpers: `rtw_set_fixed_ie`, `rtw_set_ie`, `rtw_get_ie`, `rtw_get_ie_ex`, and `rtw_ies_remove_ie`.
- Rate helpers: `rtw_get_bit_value_from_ieee_value`, `rtw_is_cckrates_included`, `rtw_is_cckratesonly_included`, `rtw_check_network_type`, `rtw_set_supported_rate`, `rtw_get_rateset_len`, and `rtw_mcs_rate`.
- Security helpers: `rtw_get_wpa_ie`, `rtw_get_wpa2_ie`, `rtw_parse_wpa_ie`, `rtw_parse_wpa2_ie`, `rtw_get_wapi_ie`, `rtw_get_sec_ie`, `rtw_get_bcn_info`, and the cipher-suite decoders.
- WPS helpers: `rtw_get_wps_ie`, `rtw_get_wps_attr`, and `rtw_get_wps_attr_content`.
- Generic element parser `rtw_ieee802_11_parse_elems` fills `struct rtw_ieee802_11_elems`.
- `rtw_macaddr_cfg` selects a MAC address from module parameter, EFUSE-provided value, device tree, or a random fallback.
- `rtw_action_frame_parse` and `action_public_str` handle action-frame classification/log naming.

## Control Flow

IE construction helpers append fixed fields or TLV elements while updating the caller's frame length. `rtw_generate_ie` builds the fixed beacon fields and SSID/rate/DS/IBSS elements for an IBSS/AP-style `registry_priv.dev_network` frame, selecting CCK/OFDM rates from the configured wireless mode.

IE search helpers scan TLV buffers from a caller-provided start and limit. `rtw_get_ie` searches by element ID with length checks. `rtw_get_ie_ex` optionally matches an OUI prefix and copies the entire IE. `rtw_ies_remove_ie` repeatedly finds and removes matching IEs by moving the remaining buffer down and shrinking the length.

Security parsing first locates WPA vendor IEs or RSN IEs, then decodes group and pairwise cipher suites and optional 802.1X AKM selectors. `rtw_get_bcn_info` reads beacon capability bits, derives encryption protocol from privacy/WPA/RSN state, captures cipher information, and records HT capability/operation snippets in `wlan_network::bcn_info`.

WPS helpers find the WPS vendor IE, then walk big-endian WPS attributes to find either the full attribute or just its content. The generic `rtw_ieee802_11_parse_elems` parser walks a management-frame IE region, records known element pointers and lengths, dispatches vendor-specific IEs by OUI/type, and returns `PARSE_OK`, `PARSE_UNKNOWN`, or `PARSE_FAILED`.

`rtw_macaddr_cfg` prefers the explicit `rtw_initmac` string when valid; otherwise it preserves the EFUSE MAC, falls back to device-tree `local-mac-address` for invalid all-zero/all-broadcast addresses, and finally generates a random Ethernet address.

## Dependencies

- Includes `drv_types.h`, `linux/hex.h`, `linux/of.h`, and `linux/unaligned.h`.
- Uses kernel helpers for endian-safe unaligned access (`get_unaligned_le16`, `get_unaligned_be16`, `get_unaligned_be24`), MAC parsing/copying, device-tree lookup, and random MAC generation.
- Shares constants and structures from driver headers: `wlan_network`, `wlan_bssid_ex`, `rtw_ieee802_11_elems`, WPA/RSN selector lengths, WME/WPS OUI definitions, wireless-mode flags, and beacon fixed-header offsets.
- Used by MLME and command code for scan interpretation, join request restructuring, AP/IBSS IE generation, and rate calculation.

## Integration Points

- `rtw_mlme.c` uses IE helpers for beacon capability extraction, WPS network filtering, security/HT capability updates, WMM/HT restructuring, and maximum-rate calculation.
- `rtw_cmd.c` join setup calls helpers such as `rtw_get_ie`, `rtw_restruct_sec_ie`, `rtw_restruct_wmm_ie`, `rtw_restructure_ht_ie`, and rate/IE utilities indirectly.
- `rtw_ioctl_set.c` relies on `rtw_mcs_rate` through `rtw_get_cur_max_rate`.
- Device initialization uses `rtw_macaddr_cfg` to sanitize or replace adapter MAC addresses.
- cfg80211 and wireless-extension reporting consume the parsed scan/security state stored in `wlan_network`.

## Risks

- Some scanners, especially `rtw_get_wapi_ie`, `rtw_get_sec_ie`, and `rtw_get_wps_ie`, advance by `in_ie[cnt + 1] + 2` and inspect OUI bytes with limited per-iteration bounds checks; malformed or truncated IE buffers rely on callers passing valid firmware-provided lengths.
- `rtw_get_wps_attr` assumes a non-null WPS IE and reads initial bytes before checking total length; callers should only pass verified WPS IEs.
- WPA/WPA2 parse functions OR pairwise cipher bits into caller-provided integers without clearing them, so callers must initialize outputs.
- Several helpers return IE lengths excluding the two-byte header in one context and including it in another; incorrect caller interpretation can cause off-by-two bugs.
- `rtw_generate_ie` has an empty HT capability branch, so generated IBSS/AP IEs may not represent full HT capability even when HT is enabled.
- `rtw_action_frame_parse` assumes a complete 3-address header and action body without checking `frame_len` against those accesses.

## Test and Build Signals

- Compile checks cover exported helper prototypes and kernel API compatibility for endian/device-tree/MAC helpers.
- Unit-style parser tests should include truncated IEs, duplicate IEs, WPA vs RSN cipher combinations, WPS attributes, unknown vendor OUIs, and IE removal from the middle/end of a buffer.
- Runtime scan tests should verify encryption protocol, pairwise/group cipher, WPS detection, HT capability extraction, and rate reporting for common AP beacons.
- MAC configuration tests should cover explicit module MAC, valid EFUSE MAC, invalid EFUSE plus device-tree fallback, and random fallback.
