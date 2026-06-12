# Research: sources/linux/net/mac80211/key.h

## Purpose

`key.h` declares mac80211 internal key constants, flags, cipher state containers, the `struct ieee80211_key` layout, and the key-management APIs used by interface, station, link, TX/RX, and driver-facing code.

## Important APIs/Data Structures

- `NUM_DEFAULT_KEYS`, `NUM_DEFAULT_MGMT_KEYS`, `NUM_DEFAULT_BEACON_KEYS`, and `INVALID_PTK_KEYIDX` define local key slot conventions.
- `enum ieee80211_internal_key_flags` records whether a key was uploaded to hardware and whether it is tainted.
- `enum ieee80211_internal_tkip_state`, `struct tkip_ctx`, and `struct tkip_ctx_rx` model TKIP phase-1 cache and RX/TX counters.
- `struct ieee80211_key` binds a key to `ieee80211_local`, `ieee80211_sub_if_data`, and optionally `sta_info`; holds list/debugfs/color metadata; and stores cipher-specific replay, PN, MIC, and crypto transform state in a union.
- `struct ieee80211_key_conf conf` is intentionally last because it contains variable-length key material.
- Function declarations cover allocation, linking, TX key selection, free paths, default key selection, link-key removal, interface/STA key freeing, re-enable after resume/reconfig, MLO link switching, and delayed tailroom decrement work.

## Control Flow

The header itself has no executable flow, but it defines the lifecycle contract used by `key.c`: allocate an unlinked key, link it into an interface/link/STA, optionally select it for TX, update default slots, remove or free keys during link/interface/STA teardown, and re-enable hardware acceleration after reconfiguration.

## Dependencies

It includes Linux list, crypto, RCU, ARC4, AES-CBC-MAC helpers, and public mac80211 definitions. It forward-declares mac80211 local/link/sub-interface and station structures to avoid including implementation headers here.

## Integration Points

- `link.c` uses `ieee80211_remove_link_keys()`, `ieee80211_free_key_list()`, and `ieee80211_key_switch_links()` during MLO link teardown and active-link changes.
- `iface.c` uses key-freeing and delayed tailroom work during interface stop and teardown.
- TX/RX crypto paths use `struct ieee80211_key` cipher unions and sequence counters.
- Driver-facing code consumes `struct ieee80211_key_conf` inside each key for set-key operations and sequence helper exports.

## Risks

- Because `conf` contains flexible key material and must remain last, layout changes can corrupt key allocation assumptions.
- Cipher union fields have different PN lengths and TID conventions; callers must use the correct cipher branch.
- RCU annotations in the structure imply that users must respect key lifetime rules rather than directly freeing linked keys.
- Slot constants are baked into default, management, beacon, and PTK handling; changing them has broad behavioral impact.

## Test/Build Signals

- Compile failures in users of `struct ieee80211_key` or key slot constants are the main build signal.
- Runtime validation comes indirectly from `key.c` warnings for invalid indexes, TID ranges, replay counters, and teardown accounting.
- Tests should include all declared lifecycle APIs through key install, default selection, link removal, STA removal, and reconfiguration paths.
