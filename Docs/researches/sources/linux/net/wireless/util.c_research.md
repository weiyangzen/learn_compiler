# Research: sources/linux/net/wireless/util.c

## Purpose

`util.c` is cfg80211's shared wireless utility implementation. It centralizes helpers for rate and channel conversion, key validation, 802.11-to-802.3 frame conversion, A-MSDU parsing, QoS classification, connection-event processing, interface type changes, bitrate calculation, information-element parsing, operating-class conversion, interface-combination checks, station queries, NAN cleanup, link removal, and radio/channel validation.

The file exports many functions used by cfg80211 internals, mac80211, and drivers. Its main role is to keep protocol math, validation rules, and common state transitions consistent across wireless subsystems.

## Important APIs/Data Structures

- Rate/channel helpers:
  - `ieee80211_get_response_rate()`, `ieee80211_mandatory_rates()`, `ieee80211_set_bitrate_flags()`.
  - `ieee80211_channel_to_freq_khz()`, `ieee80211_freq_khz_to_channel()`, `ieee80211_get_channel_khz()`.
  - `cfg80211_calculate_bitrate()` dispatches to HT, DMG, EDMG, VHT, HE, EHT, UHR, and S1G bitrate calculators.
- Key and cipher helpers:
  - `cfg80211_supported_cipher_suite()`, `cfg80211_valid_key_idx()`, and `cfg80211_validate_key_settings()`.
  - Key validation uses `struct key_params`, key index, pairwise/group role, MAC address presence, cipher suite, key length, sequence length, and wiphy feature flags.
- Frame conversion and aggregation helpers:
  - `ieee80211_hdrlen()`, `ieee80211_get_hdrlen_from_skb()`, `ieee80211_get_mesh_hdrlen()`.
  - `ieee80211_get_8023_tunnel_proto()`, `ieee80211_strip_8023_mesh_hdr()`, `ieee80211_data_to_8023_exthdr()`.
  - `ieee80211_is_valid_amsdu()` and `ieee80211_amsdu_to_8023s()`.
  - Exported LLC/SNAP headers `rfc1042_header` and `bridge_tunnel_header`.
- cfg80211 state helpers:
  - `cfg80211_upload_connect_keys()`, `cfg80211_process_wdev_events()`, `cfg80211_process_rdev_events()`, and `cfg80211_change_iface()`.
  - `cfg80211_iter_combinations()` and `cfg80211_check_combinations()` validate interface-combination limits.
  - `cfg80211_remove_link()`, `cfg80211_remove_links()`, and `cfg80211_remove_virtual_intf()` clean up MLO/AP links and virtual interfaces.
- Parsing/mapping helpers:
  - `cfg80211_classify8021d()` maps packets to 802.1D user priorities from priority, VLAN, IP DSCP, MPLS TC, QoS maps, and RFC8325 defaults.
  - `cfg80211_get_p2p_attr()`, `ieee80211_ie_split_ric()`, and `ieee80211_fragment_element()` parse or build 802.11 information elements.
  - `ieee80211_operating_class_to_band()`, `ieee80211_operating_class_to_chandef()`, and `ieee80211_chandef_to_operating_class()` map operating classes and channel definitions.

## Control Flow

The early rate/channel helpers perform direct table or formula lookups. Mandatory-rate setup walks each supported band and marks mandatory flags based on band-specific standards. Channel conversion uses band-specific channel numbering rules, including special handling for 2.4 GHz channel 14, 4.9 GHz public-safety channels, 6 GHz channel 2, 60 GHz, S1G, and light communication.

Key validation first bounds the key index according to pairwise/group use and wiphy capabilities, then enforces relationship rules such as pairwise keys requiring a MAC address and group keys rejecting MAC addresses unless IBSS RSN is supported. It then validates cipher-specific key index, mode, key length, sequence length, and finally checks that the cipher suite is advertised by the wiphy.

Frame conversion starts from 802.11 header classification. `ieee80211_hdrlen()` computes the header size from frame control bits. `ieee80211_data_to_8023_exthdr()` rejects non-data frames, validates ToDS/FromDS combinations against interface type, derives Ethernet source/destination addresses, strips RFC1042/bridge tunnel encapsulation when present, and inserts or fills an Ethernet header. Mesh-specific helpers account for mesh address-extension lengths.

A-MSDU handling validates and splits aggregated subframes. `ieee80211_is_valid_amsdu()` walks subframe headers and padding. `ieee80211_amsdu_to_8023s()` copies or reuses skb data for each subframe, optionally filters DA/SA, mitigates A-MSDU aggregation injection by detecting RFC1042-shaped payloads in the first subframe, converts tunnel headers, queues resulting Ethernet frames, and purges the output list on parse/allocation failure.

Event processing drains `wdev->event_list` under `event_lock`, drops the spinlock before invoking cfg80211 state-machine callbacks, dispatches by event type, frees each event, and repeats. rdev event processing iterates all wireless devices under the wiphy mutex.

`cfg80211_change_iface()` is a guarded interface-type transition. It rejects unsupported transitions, bridge-conflicting station/IBSS conversions, AP VLAN/NAN transitions, and missing driver support. For real type changes it clears 4-address mode and QoS maps, leaves current mode, processes queued events, purges MLME registrations, resets per-mode/per-link state, calls `rdev_change_virtual_intf()`, updates bridge flags, and adjusts interface counters for running devices.

Bitrate calculation dispatches from `rate_info->flags` to the relevant PHY calculator. Each calculator validates MCS/bandwidth/NSS/GI/RU fields, uses tables or formulae, applies guard interval, DCM, UHR interference mitigation, or bonded-channel scaling, and returns 100 kbit/s units. Invalid combinations warn and return zero.

Interface-combination checking computes the active beacon interval GCD, counts requested interface types, selects either per-radio or whole-wiphy combinations, consumes limits against requested iftypes, checks radar widths/regions, verifies software-iftype exclusions, enforces beacon interval constraints, and invokes the caller's iterator for each matching combination. `cfg80211_check_combinations()` succeeds only if at least one combination matched.

## Dependencies

- Public kernel/network headers: export, bitops, etherdevice, slab, IEEE 802.11 definitions, IP/DSCP, VLAN, MPLS, GCD, bitfield, and speculation-safe indexing.
- cfg80211 public API from `<net/cfg80211.h>`.
- Local cfg80211 internals from `"core.h"` and `"rdev-ops.h"`.
- skb APIs, RCU accessors, wiphy locks, netdevice flags, rf/channel helpers, and driver operation wrappers.
- Standards encoded in the code include IEEE 802.11 channel/rate/header rules, IEEE 802.1H LLC/SNAP encapsulation, IEEE 802.1D priority mapping, RFC8325 DSCP mapping, P2P vendor IE layout, and operating class tables.

## Integration Points

- `cfg80211-y` includes `util.o`, so these helpers are part of the cfg80211 module/core build.
- Many functions are exported with `EXPORT_SYMBOL()` for use by other wireless code and drivers.
- rdev operation wrappers are called for key upload, interface changes, station queries, link deletion, and virtual interface deletion.
- MLME and connection state machines consume event processing and connect-key upload helpers.
- mac80211/data-path code can use the frame conversion, A-MSDU, QoS, and rate/channel helpers.
- Regulatory, DFS, and multi-radio constraints feed interface-combination and radio/channel validation paths.

## Risks

- Key validation is security-sensitive. Incorrect key index, sequence, cipher, or pairwise/group handling can accept invalid keys or reject valid management-frame protection and Extended Key ID configurations.
- Frame conversion and A-MSDU parsing are attack-exposed. Bounds checks, padding math, mesh header length, skb fragment reuse, and aggregation-injection detection must remain correct.
- Bitrate calculators encode complex PHY rules. New MCS, GI, RU, bandwidth, or UHR/EHT combinations can be misreported if `rate_info` semantics evolve without matching updates.
- `cfg80211_change_iface()` resets multiple state regions and calls driver operations while relying on the wiphy mutex. Missing cleanup or counter updates can leave stale MLME/link/QoS state.
- Interface-combination checks combine current runtime state, requested parameters, DFS regions, software iftypes, and per-radio constraints. Small mistakes can allow unsupported concurrency or block valid configurations.
- `cfg80211_classify8021d()` touches packet headers and maps priorities; malformed skb layout or mapping changes can affect QoS behavior.

## Test/Build Signals

- Build coverage should include cfg80211 with `util.o` and all referenced exported symbols. Warnings in bitrate and mandatory-rate helpers are useful signals for invalid driver-provided capabilities.
- Unit-style or targeted tests should exercise channel/frequency round trips, mandatory rate masks, cipher/key validation matrixes, 802.11 header length cases, mesh header stripping, A-MSDU validation/splitting, and DSCP/VLAN/MPLS priority classification.
- Integration tests should cover interface type changes, active connection event draining, connect-key upload, station queries, AP link removal, and interface-combination acceptance/rejection.
- Runtime debug signals include `WARN_ON()`, `WARN_ON_ONCE()`, and `WARN_ONCE()` for impossible bands, missing mandatory rates, invalid rate encodings, and invalid state transitions.
