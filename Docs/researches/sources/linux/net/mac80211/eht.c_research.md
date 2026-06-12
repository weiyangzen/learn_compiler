# Research: sources/linux/net/mac80211/eht.c

## Purpose
`eht.c` handles selected 802.11be EHT functionality in mac80211. It converts peer EHT capability IEs into station capability state and processes received EML Operation Mode Notification action frames for MLO peers.

## Important APIs/Data Structures
`ieee80211_eht_cap_ie_to_sta_eht_cap()` fills `struct ieee80211_sta_eht_cap` inside a `struct link_sta_info`. `ieee80211_rx_eml_op_mode_notif()` validates and handles EML operation notifications. The file uses `struct ieee80211_eht_cap_elem`, `struct ieee80211_he_cap_elem`, `struct ieee80211_eml_params`, `struct sta_info`, RX status link metadata, and the driver wrapper `drv_set_eml_op_mode()`.

## Control Flow
Capability conversion zeroes old EHT state, verifies that EHT is present and supported for the VIF type, computes MCS/NSS length from HE/EHT data, optionally computes PPE threshold length, validates total IE length, copies fixed and optional capability fields, marks `has_eht`, recalculates bandwidth, and updates 2.4 GHz MPDU/AMSDU aggregate length. EML notification receive first rejects non-MLD and invalid control combinations, validates interface extended capabilities and RX link validity, finds the station, parses optional EMLSR or EMLMR fields with bounds checks, ensures the requested link bitmap is within active links, calls the driver, and sends a response notification echoing permitted fields.

## Dependencies
The file depends on mac80211 internals, EHT/HE helper functions from cfg80211/mac80211, skb allocation/transmit helpers, station lookup, `cfg80211_get_iftype_ext_capa()`, unaligned little-endian accessors, and driver EML callback support.

## Integration Points
Association and station capability parsing call the EHT capability converter to populate per-link station state used by rate control and debugfs. Management RX dispatch calls `ieee80211_rx_eml_op_mode_notif()` for protected EHT action frames. Drivers integrate through `set_eml_op_mode`, and responses are transmitted through `ieee80211_tx_skb()`.

## Risks
EHT IE parsing is length-sensitive because optional MCS/NSS and PPE fields vary by peer capabilities. EML notification parsing reads optional fields based on control bits and must keep `opt_len` consistent with the response payload. Invalid simultaneous EMLSR/EMLMR states are rejected, but driver acceptance still gates the final response. The 2.4 GHz aggregate-length update is special-cased and must remain consistent with VHT/HE handling on other bands.

## Test/Build Signals
Build with EHT/MLO-capable mac80211. Runtime signals include correct station `has_eht` state after association, expected bandwidth and aggregate limits, rejection of malformed short EHT/EML frames, driver `set_eml_op_mode` callback invocation for valid notifications, and transmitted EML operation notification responses only after driver success.
