# Research: sources/linux/include/linux/ieee80211-eht.h

## Purpose
This header defines IEEE 802.11be EHT and multi-link operation wire-format structures, capability bit masks, size validators, and field extraction helpers. It supports parsing and constructing EHT capabilities, EHT operation, bandwidth indication, TID-to-link mapping, and multi-link elements.

## Important APIs/Data Structures
Important structures include `struct ieee80211_ttlm_elem`, `struct ieee80211_eht_cap_elem_fixed`, `struct ieee80211_eht_cap_elem`, `struct ieee80211_eht_operation`, `struct ieee80211_eht_operation_info`, `struct ieee80211_multi_link_elem`, common-info variants for BASIC/PREQ/TDLS MLEs, `struct ieee80211_mle_per_sta_profile`, and `struct ieee80211_bandwidth_indication`. Helpers include `ieee80211_eht_mcs_nss_size()`, `ieee80211_eht_ppe_size()`, `ieee80211_eht_capa_size_ok()`, `ieee80211_eht_oper_size_ok()`, `ieee80211_eht_oper_dis_subchan_bitmap()`, `ieee80211_bandwidth_indication_size_ok()`, `ieee80211_mle_size_ok()`, `ieee80211_mle_type_ok()`, MLE common-field accessors, per-STA profile validators, TID-to-link mapping validation, EML timing conversion helpers, and `for_each_mle_subelement`.

## Control Flow
Parsing code first validates variable-length elements with the relevant `_size_ok()` helper. Capability parsing uses HE capability context plus EHT PHY flags to compute MCS/NSS and PPE lengths. EHT operation parsing checks optional operation information and disabled subchannel bitmap presence. MLE parsing validates the common block based on the control type and presence bits, then accessors walk optional fields in the fixed order defined by the bitmask.

## Dependencies
The header includes `linux/types.h`, `linux/if_ether.h`, and `linux/ieee80211-he.h`. It relies on bitfield helpers such as `u16_get_bits()`, endian helpers, `get_unaligned_le16()`, `hweight16()`, `DIV_ROUND_UP()`, and generic 802.11 element iteration macros from broader include context.

## Integration Points
mac80211/cfg80211 parsers, AP/station association code, multi-link device handling, EHT capability negotiation, channel-width handling, and beacon/probe response parsing are primary consumers. It explicitly builds on HE capabilities for size calculations.

## Risks
Most accessors assume prior validation with the matching `_size_ok()` or `_type_ok()` helper; skipping validation risks out-of-bounds reads. Presence-bit ordering in MLE common fields is subtle, and adding new fields requires updating all offset-walking helpers consistently. EHT draft/spec evolution can change bit meanings and lengths. `u8` length accounting must remain below overflow-prone combinations.

## Test/Build Signals
Build signals come from wireless stack configurations that parse EHT or MLO elements. Runtime tests should include malformed/truncated IEs, all combinations of EHT operation optional fields, MLE type and common-length validation, per-STA profile parsing, disabled subchannel bitmap extraction, and EML timing conversions.
