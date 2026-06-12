# Research: sources/linux/drivers/net/wireless/ath/ath10k/p2p.h

## Purpose

`p2p.h` is the small public interface for ath10k P2P Notice of Absence updates. It lets other ath10k components update NOA state either by direct virtual-interface pointer or by firmware vdev id without exposing the IE-building internals from `p2p.c`.

## Important APIs/Data Structures

- `struct ath10k_vif` is forward-declared as the direct update target.
- `struct wmi_p2p_noa_info` is forward-declared as the firmware-origin NOA payload.
- `ath10k_p2p_noa_update()` updates one `ath10k_vif`.
- `ath10k_p2p_noa_update_by_vdev_id()` searches active interfaces on an `ath10k` device and updates the interface with the matching `vdev_id`.

## Control Flow

The header contributes no executable flow. Its declarations define two entry points: a caller that already owns or has located an `ath10k_vif` uses the direct updater, while firmware-event code that only has a vdev id uses the vdev-id helper and lets `p2p.c` perform the mac80211 interface iteration.

## Dependencies

The file intentionally avoids heavy includes and relies on forward declarations. It depends conceptually on ath10k core types and WMI P2P NOA structures, but users of the header provide the concrete definitions through their own includes.

## Integration Points

`p2p.h` is included by P2P implementation code and by components that receive P2P NOA firmware events. It keeps the integration boundary narrow: callers pass opaque driver and WMI objects, and the implementation handles locking, allocation, and storage in AP vif state.

## Risks

Because the header forward-declares `struct ath10k` only indirectly through the function prototype and does not itself include `core.h`, translation units must include a definition or declaration for `struct ath10k` before using the vdev-id API. There is no documented locking contract in the header, so callers rely on implementation behavior.

## Test/Build Signals

The main build signal is that all P2P NOA callers compile with the forward declarations and include ordering. Runtime behavior is covered through `p2p.c`: firmware NOA events should update or clear beacon P2P NOA information without stale pointers or lockdep warnings.
