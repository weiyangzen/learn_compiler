# Research: sources/linux/drivers/net/wireless/ath/ath12k/p2p.c

## Purpose

This file converts firmware P2P Notice of Absence information into a mac80211-compatible vendor-specific P2P IE and stores it on the matching AP vif. It lets ath12k update beacon/probe-response P2P NOA data when firmware reports changed absence schedules.

## Important APIs/Data Structures

- `ath12k_p2p_noa_update()` updates one `struct ath12k_link_vif` under `ar->data_lock`.
- `ath12k_p2p_noa_update_by_vdev_id()` finds an active interface by `struct ath12k`, `vdev_id`, and default link, then updates it.
- `ath12k_p2p_noa_ie_fill()` writes a `WLAN_EID_VENDOR_SPECIFIC` WFA P2P IE containing `struct ieee80211_p2p_noa_attr` and descriptors.
- `ath12k_p2p_noa_ie_len_compute()` returns zero when firmware reports no descriptors and no opportunistic power save.
- `arvif->ahvif->u.ap.noa_data` and `noa_len` hold the allocated IE blob.

## Control Flow

Firmware NOA data enters through `ath12k_p2p_noa_update()` or the vdev lookup wrapper. The update path clears any old `noa_data`, computes the required IE length, allocates with `GFP_ATOMIC` while holding the data lock, fills the P2P vendor IE, and assigns the new pointer/length. The vdev-id path uses `ieee80211_iterate_active_interfaces_atomic()` and updates only an active default-link vif whose `ar` and `vdev_id` match the event.

## Dependencies

- mac80211 P2P definitions from `<net/mac80211.h>`.
- ath12k core/vif types from `core.h`, helper declarations from `mac.h`, and firmware NOA layout/bit definitions from `wmi.h`.
- Spinlock protection from `ar->data_lock`; update helpers assert or acquire this lock.

## Integration Points

- WMI event handling can call `ath12k_p2p_noa_update_by_vdev_id()` when firmware reports NOA for a vdev.
- MAC beacon/probe-response generation consumes `ahvif->u.ap.noa_data` through `ath12k_mac_add_p2p_noa_ie()`.
- mac80211 active-interface iteration provides the bridge from firmware vdev identifiers to host vif state.

## Risks

- The IE writer assumes the computed length and firmware descriptor count are valid. A mismatch between WMI descriptor limits and mac80211 P2P structures could overrun the allocated blob.
- Allocation is atomic because updates occur under spinlock/atomic interface iteration; allocation failure silently leaves no NOA IE.
- Only `ahvif->deflink` is checked in the iterator, so future non-default-link P2P support would need changes.
- `noa_data` ownership is manual; every replacement frees the previous pointer under lock.

## Test/Build Signals

- Build signal: WMI NOA bit macros and `ieee80211_p2p_noa_attr` definitions must match this encoding.
- Runtime signal: P2P GO beacons/probe responses include or remove the NOA IE as firmware toggles descriptor count/opportunistic power save.
- Negative signal: allocation failure or zero-length NOA results in `noa_len == 0`, which should omit the IE without crashing.
