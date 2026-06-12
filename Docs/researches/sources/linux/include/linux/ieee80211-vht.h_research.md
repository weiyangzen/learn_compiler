# Research: sources/linux/include/linux/ieee80211-vht.h

## Purpose
This header defines IEEE 802.11ac VHT capability and operation structures, capability masks, channel-width enums, MCS support encodings, operating-mode notification bits, and an exported helper for deriving maximum VHT spatial streams.

## Important APIs/Data Structures
Core structures are `struct ieee80211_vht_mcs_info`, `struct ieee80211_vht_cap`, and `struct ieee80211_vht_operation`. Enums describe VHT operating mode bits, maximum A-MPDU length exponent values, MCS support values, channel widths, and VHT action codes. Constants define max MPDU sizes, NSS masks in rate fields, extended NSS bandwidth capability, and the complete VHT capability bitfield. `ieee80211_get_vht_max_nss()` is declared for cfg80211-exported NSS derivation.

## Control Flow
Parsing code maps VHT capability/operation IEs to packed structures and applies masks to capability and MCS fields. Rate-control or association code may call `ieee80211_get_vht_max_nss()` with peer capabilities, bandwidth, MCS, local extended-NSS support, and operating-mode NSS to determine usable spatial streams.

## Dependencies
The header includes `linux/types.h` and `linux/if_ether.h`. It relies on little-endian fields in wire structures and external cfg80211 implementation for `ieee80211_get_vht_max_nss()`.

## Integration Points
cfg80211, mac80211, wireless drivers, rate control, association handling, operating-mode notification action handling, and 5 GHz/6 GHz channel-width negotiation consume this header. HE 6 GHz capability definitions also reuse VHT A-MPDU and MPDU encodings.

## Risks
VHT MCS maps use two-bit per-stream encodings where `3` means unsupported; misinterpreting this can advertise invalid rates. Extended NSS bandwidth support changes maximum NSS by bandwidth/MCS, so callers should use the helper instead of ad hoc parsing. Packed little-endian fields require conversion before arithmetic or bit tests on multi-byte values.

## Test/Build Signals
Build signals are VHT-capable wireless configurations and cfg80211 exports. Runtime tests should cover VHT capability parsing, MCS map decoding, operating-mode notification, extended NSS bandwidth cases, 160/80+80 channel widths, and `ieee80211_get_vht_max_nss()` edge cases.
