# Research: sources/linux/net/mac80211/wme.c

## Purpose

`wme.c` implements mac80211 WME/WMM queue selection and QoS header population. It maps packet priorities to access categories, applies admission-control downgrades, handles reserved TIDs, and writes QoS control fields before transmission.

## Important APIs and Data Structures

- `ieee802_1d_to_ac[8]` maps 802.1D priorities to mac80211 access categories.
- `ieee80211_select_queue_80211()` selects a queue for already-formed 802.11 frames.
- `ieee80211_select_queue()` classifies Ethernet-style frames before 802.11 conversion.
- `ieee80211_set_qos_hdr()` writes TID, no-ack policy, and mesh-control presence into QoS control bytes.
- State comes from `struct ieee80211_sub_if_data`, `struct sta_info`, `struct sk_buff`, `struct ieee80211_hdr`, `struct mac80211_qos_map`, and managed-mode TSPEC/admission-control fields.

## Control Flow

Queue selection first ensures an SKB hash exists before possible software encryption. Non-QoS traffic falls back to best effort. QoS traffic derives a priority from an existing QoS control field, control-port protocol, mesh/OCB requirements, station WME support, or cfg80211 DSCP-to-802.1D classification. The priority is then downgraded while admission control blocks its AC unless a matching TSPEC is admitted; reserved station TIDs are remapped to an adjacent TID. QoS header writing preserves unrelated bits, sets no-ack for multicast or configured TIDs, and marks mesh-control presence for mesh data frames.

## Dependencies

The file depends on netdevice/skbuff/module/type headers, IP packet classification helpers, packet scheduler constants, public mac80211 APIs, and internal `ieee80211_i.h` and `wme.h`.

## Integration Points

TX path queue selection uses these helpers before enqueueing frames to hardware queues. QoS map configuration from cfg80211 influences classification. Mesh, OCB, managed-mode admission control, control-port frames, and injected frames all have special integration behavior.

## Risks

Wrong priority mapping can cause user-visible QoS regression or break WPA/TKIP MIC assumptions for non-QoS frames. Admission-control downgrade loops must eventually fall back when AP configuration marks all lower ACs as admission-controlled. Injected frames must preserve caller-supplied QoS control while still honoring no-ack policy. Reserved TID remapping affects aggregation and must match station state.

## Test and Build Signals

Build signals include successful compilation with cfg80211 QoS maps and mesh/OCB support. Runtime signals include expected AC selection for each 802.1D priority, correct downgrade behavior under `wmm_acm`, correct control-port priority, no-ack flag setting for multicast/noack map, preserved QoS fields on injected frames, and mesh QoS control byte updates.
