# Research: sources/linux/drivers/net/wireless/realtek/rtw89/util.h

## Purpose
This header exposes small shared utilities for rtw89, including PN bit masks, vif iteration helpers, signed division helpers, masked Ethernet address copy, CCMP header PN extraction, and dBm conversion prototypes.

## Important APIs/Data Structures
Macros define six key PN byte masks and `rtw89_iterate_vifs_bh()`/`rtw89_for_each_rtwvif()` iteration patterns. Inline helpers are `rtw89_rtwvif_in_list()`, `s32_div_u32_round_down()`, `s32_div_u32_round_closest()`, `ether_addr_copy_mask()`, and `ccmp_hdr2pn()`. Function prototypes mirror `util.c` exports for dBm/linear conversion and trailing ellipsis formatting.

## Control Flow
The header’s inline logic is direct: vif-list membership asserts the wiphy lock and scans `rtwvifs_list`; signed division normalizes negative remainders to round down; address masking zeroes destination bytes unless selected by bit mask; CCMP PN extraction maps header bytes into the driver’s packed PN layout.

## Dependencies
The header includes `core.h` for device, vif, and lockdep context. It relies on kernel bitfield helpers, Ethernet address helpers, and mac80211 interface iteration APIs.

## Integration Points
Vif-list iteration and membership are used by code that must manipulate `rtwvifs_list` under the wiphy mutex, including SER/WoW/SAR paths. PN masks and `ccmp_hdr2pn()` are relevant to security/key handling, while masked address copy is used by WoW pattern classification.

## Risks
`rtw89_for_each_rtwvif()` assumes the caller holds the wiphy mutex. `s32_div_u32_round_down()` documents a divisor range expectation because it casts to signed. `ccmp_hdr2pn()` assumes the caller passes a CCMP/GCMP-style 8-byte security header layout.

## Test/Build Signals
Build signals include inlining against `core.h` types. Runtime signals include lockdep passing for vif-list scans, correct WoW pattern DA masking, and correct PN reconstruction when WoW resumes key state.
