# Research: sources/linux/include/linux/ieee80211-ht.h

## Purpose
This header defines IEEE 802.11n HT frame and information-element formats plus related constants for MCS sets, channel width, aggregation, block acknowledgments, SM power save, and HT action codes.

## Important APIs/Data Structures
Key structures are `struct ieee80211_bar`, `struct ieee80211_mcs_info`, `struct ieee80211_ht_cap`, and `struct ieee80211_ht_operation`. Important constants include HT MPDU length limits, `IEEE80211_HT_CTL_LEN`, BAR control masks, `IEEE80211_HT_MCS_MASK_LEN`, MCS TX/RX masks, `IEEE80211_HT_MCS_CHAINS()`, HT capability masks, A-MPDU parameter masks, max A-MPDU length enum values, MPDU spacing enum values, HT operation masks, block-ack parameter masks, and HT/BACK action-code enums.

## Control Flow
The header is mostly declarative. Parsing code maps management-frame IE payloads onto packed structures, applies masks/shifts to interpret capabilities and operation parameters, and uses MCS bitmap helpers to derive stream/rate support. Block-ack code uses BAR and ADDBA/DELBA masks to negotiate aggregation state.

## Dependencies
The header includes `linux/types.h` and `linux/if_ether.h` for fixed-width types and Ethernet address length. It assumes broader 802.11 frame-control constants are included by users that need them.

## Integration Points
mac80211, cfg80211, wireless drivers, rate control, aggregation setup, and management-frame parsing use these definitions. Later capability generations reference HT aggregation and SMPS constants.

## Risks
The packed structures mirror wire formats, so endian conversion is required for little-endian fields. MCS maps have compact encodings and special cases such as MCS 32 and unequal modulation. Incorrect A-MPDU buffer limits can break block-ack negotiation or exceed peer capabilities.

## Test/Build Signals
Build coverage comes from wireless stack configurations. Runtime signals include correct parsing of HT capabilities/operation IEs, rate-control handling of MCS maps, ADDBA/DELBA negotiation, SMPS action processing, and interoperability with HT-only stations.
