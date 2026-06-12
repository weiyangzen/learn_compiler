# Research: sources/linux/drivers/staging/rtl8723bs/include/wlan_bssdef.h

## Purpose
`wlan_bssdef.h` defines the rtl8723bs driver's internal BSS, SSID, rate, authentication, encryption, and power-save data shapes. It preserves NDIS-style 802.11 naming used by the Realtek codebase while providing the packed `wlan_bssid_ex` record that scan, join, cfg80211, and MLME paths pass around.

## Important APIs/Data Structures
- `MAX_IE_SZ`, `NDIS_802_11_LENGTH_SSID`, `NDIS_802_11_LENGTH_RATES`, and `NDIS_802_11_LENGTH_RATES_EX` bound scan IEs, SSIDs, and legacy rate arrays.
- `struct ndis_802_11_ssid` stores an SSID length plus a 32-byte SSID buffer.
- `enum ndis_802_11_network_type`, `enum ndis_802_11_network_infrastructure`, and `enum ndis_802_11_authentication_mode` encode PHY, infrastructure, and auth mode decisions.
- `struct ndis_802_11_conf` carries beacon period, ATIM window, and `ds_config`, which comments note is treated as a channel number by firmware-facing code.
- `struct wlan_phy_info` stores signal strength/quality percentages.
- `struct wlan_bcn_info` caches parsed encryption and HT beacon data.
- `struct wlan_bssid_ex` is the packed, variable-sized network descriptor: MAC, SSID, privacy, RSSI, network type, configuration, supported rates, PHY info, IE length, and IE bytes.
- `get_wlan_bssid_ex_sz()` computes the effective size using `ie_length`.
- `struct wlan_network` wraps `wlan_bssid_ex` with list membership, scan timestamps, join status, and parsed beacon info.

## Control Flow
This header has no runtime control flow beyond the inline size helper. Its definitions establish how scan results are allocated, copied, compared, and reported. Producers fill `wlan_bssid_ex` from beacons/probe responses, then attach it to a `wlan_network` on MLME scan lists. Consumers use the SSID, MAC, channel, IE buffer, and beacon metadata to join networks, inform cfg80211, or configure AP/IBSS state.

## Dependencies
The structures rely on kernel-style types and list primitives, including `u8`, `u16`, `u32`, `uint`, `long`, `ETH_ALEN`, and `struct list_head`. The file is consumed by the rtl8723bs driver headers and source files that include the broader driver type set.

## Integration Points
`ioctl_cfg80211.c` reads `struct wlan_network` and `struct wlan_bssid_ex` fields when informing cfg80211 of BSS entries, checking a BSS, joining IBSS, connecting, and setting SSID/authentication state. `os_intfs.c` uses `Ndis802_11IBSS`, `Ndis802_11Infrastructure`, and `Ndis802_11APMode` while loading registry defaults and changing interface mode. Security paths share the NDIS auth/encryption constants with connection and key setup code.

## Risks
- `wlan_bssid_ex` has a fixed 768-byte IE array; callers must validate `ie_length` before copying or computing sizes.
- `get_wlan_bssid_ex_sz()` trusts `bss->ie_length`, so corrupt or unchecked lengths can produce oversized values.
- `ds_config` is documented as channel-oriented in firmware paths despite the NDIS frequency-oriented name, which can cause unit confusion.
- The packed layout is ABI-sensitive; changing field order or packing can break copied scan records.

## Test/Build Signals
- Build coverage catches type and enum name drift across MLME, cfg80211, and OS interface code.
- Scan tests should include oversized IE data, channel 14, hidden SSIDs, and WPA/WPA2/WAPI IEs.
- Connection tests should cover infrastructure, ad-hoc, and AP mode transitions using the NDIS infrastructure values.
- Static analysis should verify all `ie_length` users bound copies against `MAX_IE_SZ`.
