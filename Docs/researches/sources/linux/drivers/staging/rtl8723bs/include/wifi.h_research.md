# Research: sources/linux/drivers/staging/rtl8723bs/include/wifi.h

## Purpose
Defines driver-local 802.11 frame-control constants, frame subtype values, frame field access/mutation macros, management IE offsets/lengths, WMM/HT/BA element structures, and action/WMM constants.

## Important APIs/Data Structures
Frame subtype enums cover management, control, data, and QoS data frames. Macros set/get ToDS, FromDS, more-frag, retry, power-management, more-data, privacy, order, type, subtype, sequence, fragment, duration, QoS priority, EOSP, ack policy, AMSDU, AID, and address pointers. Constants define management IE offsets, fixed field lengths, auth/status/reason fields, WMM IE lengths, action categories, and HT capability flags. Structures include `ieee80211_ht_addt_info`, `HT_caps_element`, `HT_info_element`, `AC_param`, `WMM_para_element`, and `ADDBA_request`.

## Control Flow
RX parsing uses macros to decode frame control, addresses, sequence, QoS, and management fields. TX/management generation uses setters to construct headers and IEs. MLME extension handlers use the WMM/HT/ADDBA structures when processing association responses, beacons, and action frames.

## Dependencies
Depends on endian conversion helpers (`cpu_to_le16`, `le16_to_cpu`) and `BIT*` macros. Complements `ieee80211.h` parsing helpers.

## Integration Points
Used by `rtw_mlme_ext.h` management handlers, `rtw_recv.h` attribute parsing, `rtw_xmit.h` WLAN header construction, HT handling in `rtw_ht.h`, and BA/action handling.

## Risks
Macros perform pointer casts and unaligned little-endian access; callers must pass valid frame buffers of sufficient length. Field setters mutate packet memory directly. Incorrect offsets cause frame corruption or out-of-bounds reads.

## Test/Build Signals
Runtime signals include correct management/data frame parsing, association/auth/BA exchanges, QoS behavior, and no malformed headers in transmitted frames.
