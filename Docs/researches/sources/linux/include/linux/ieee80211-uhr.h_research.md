# Research: sources/linux/include/linux/ieee80211-uhr.h

## Purpose
This header defines emerging IEEE 802.11 UHR operation and capability layouts, including DPS, NPCA, P-EDCA, DBE, UHR MAC/PHY capability masks, SMD information, size validators, and accessors for optional operation/capability subfields.

## Important APIs/Data Structures
`struct ieee80211_uhr_operation` contains operation parameters, a basic MCS/NSS set, and variable fields. Optional operation substructures include `struct ieee80211_uhr_dps_info`, `struct ieee80211_uhr_npca_info`, `struct ieee80211_uhr_p_edca_info`, and `struct ieee80211_uhr_dbe_info`. `enum ieee80211_uhr_dbe_oper_bw` defines DBE operational bandwidth values.

Capability structures include `struct ieee80211_uhr_cap_mac`, `struct ieee80211_uhr_cap`, and `struct ieee80211_uhr_cap_phy`, with DBE maximum bandwidth enum values. `struct ieee80211_smd_info` stores SMD identifier, capabilities, and timeout.

Inline helpers include `ieee80211_uhr_oper_size_ok()`, `ieee80211_uhr_npca_info()`, `ieee80211_uhr_npca_dis_subch_bitmap()`, `ieee80211_uhr_capa_size_ok()`, and `ieee80211_uhr_phy_cap()`.

## Control Flow
Operation validation starts with the fixed UHR operation length. For beacons, no additional operation fields are expected. For non-beacon elements, enabled bits in `params` determine sequential optional fields: DPS fixed 4 bytes, NPCA fixed 4 bytes plus optional disabled-subchannel bitmap, P-EDCA fixed 3 bytes, and DBE fixed 1 byte plus optional disabled-subchannel bitmap.

NPCA accessors walk the same sequential layout, skipping DPS when present, and return NULL if NPCA or its disabled-subchannel bitmap is absent. Capability validation starts with MAC plus PHY minimum length; for AP-originated data with DBE support, it accounts for the DBE capability byte and optional EHT MCS maps for 160 and 320 MHz before locating the PHY capability.

## Dependencies
The header includes `<linux/types.h>` and `<linux/if_ether.h>`. It uses packed structures, little-endian fields, `cpu_to_le16()`, `cpu_to_le32()`, `ETH_ALEN`, and bit masks.

## Integration Points
It integrates with wireless management-frame parsing for UHR operation/capability elements, especially dynamic power save, NPCA, parameterized EDCA, DBE bandwidth/subchannel state, UHR MAC/PHY capabilities, and SMD information.

## Risks
This is draft/new protocol surface, so field definitions may evolve. Optional operation fields are positional; accessors are valid only after `ieee80211_uhr_oper_size_ok(..., false)` for non-beacon elements. AP/non-AP capability layout differs when DBE is supported, so passing the wrong `from_ap` value mislocates PHY data. Endian comparisons are done against little-endian params and must remain consistent.

## Test/Build Signals
Build signals are wireless stack and driver compilation with UHR definitions. Runtime tests should cover operation size validation for beacon and non-beacon contexts, all optional field combinations, NPCA/DBE disabled-subchannel bitmap extraction, AP/non-AP capability sizes, DBE EHT MCS map presence, and malformed short element rejection.
