# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_ht.h

## Purpose
Defines HT capability state and helper macros for 802.11n aggregation, channel width, short GI, LDPC/STBC, beamforming, and coexistence.

## Important APIs/Data Structures
`struct ht_priv` stores HT enablement, AMPDU/AMSDU settings, coexistence flag, aggregation lengths, min spacing, channel offset, SGI flags, aggregation bitmaps, LDPC/STBC/beamforming capabilities, and a kernel `ieee80211_ht_cap`. Enums define AMPDU sizes and Realtek HT capability use bits. Macros set BSS coexistence extended capability and read LDPC/TX STBC/RX STBC bits from HT capability elements.

## Control Flow
During association or AP setup, MLME code parses HT IEs into `ht_priv`, updates aggregation and capability flags, and uses those values to choose rates, AMPDU behavior, and TX descriptor fields.

## Dependencies
Depends on `struct ieee80211_ht_cap` and little-endian bit macros. Used with `wifi.h` HT element structures and MLME handlers.

## Integration Points
Integrated into `mlme_priv`, `sta_info`, TX rate/descriptor setup, RX reorder control, and MLME extension HT handlers (`HT_caps_handler`, `HT_info_handler`, `HTOnAssocRsp`).

## Risks
Incorrect HT capability parsing can enable unsupported aggregation, LDPC, STBC, or SGI. Aggregation settings interact with reorder timers and station-specific state.

## Test/Build Signals
Runtime signals include successful 802.11n association, negotiated AMPDU size/spacing, stable reorder behavior, and correct MCS/SGI rate selection.
