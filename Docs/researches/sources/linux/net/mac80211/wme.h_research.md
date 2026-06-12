# Research: sources/linux/net/mac80211/wme.h

## Purpose

`wme.h` declares the internal mac80211 WME/WMM queue-selection and QoS-header helper interface.

## Important APIs and Data Structures

- `ieee80211_select_queue_80211()` selects an access category for an SKB that already carries an 802.11 header.
- `ieee80211_select_queue()` selects an access category for normal data path SKBs using station and interface state.
- `ieee80211_set_qos_hdr()` fills or preserves QoS control bytes in an 802.11 data header.
- The prototypes expose `struct ieee80211_sub_if_data`, `struct sta_info`, `struct sk_buff`, and `struct ieee80211_hdr`.

## Control Flow

The header has no direct execution. It defines the queue-selection sequence used by TX: classify or read packet priority, select an AC, then update the QoS header before final transmission.

## Dependencies

It includes netdevice definitions and internal `ieee80211_i.h`, which provides mac80211 interface/station state and access-category constants used by callers and `wme.c`.

## Integration Points

`wme.c` implements the declared functions. TX code and utility code include this header when they need access-category selection or QoS header finalization.

## Risks

The declared functions mutate `skb->priority` and packet header bytes; callers must invoke them at a point where SKB data is writable and priority changes are expected. The header is internal and relies on mac80211 private structures, so it should not be treated as a driver ABI.

## Test and Build Signals

Build signals include prototype consistency with `wme.c` and successful inclusion from TX-related mac80211 code. Runtime validation includes correct queue selection for QoS/non-QoS stations and correct QoS control output after TX preparation.
