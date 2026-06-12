# Research: sources/linux/drivers/net/wireless/ath/ath12k/p2p.h

## Purpose

This header declares the small P2P NOA update interface used by ath12k WMI/MAC code and defines the iterator argument structure for vdev-based NOA updates.

## Important APIs/Data Structures

- `struct ath12k_p2p_noa_arg` bundles `vdev_id`, `struct ath12k *`, and firmware NOA info for mac80211 interface iteration.
- `ath12k_p2p_noa_update()` updates NOA state on a known link vif.
- `ath12k_p2p_noa_update_by_vdev_id()` resolves an ath12k/vdev pair to an active vif before updating NOA state.

## Control Flow

The header supports two paths: direct updates when the caller already has `struct ath12k_link_vif`, and indirect updates when the caller only has firmware event context (`ar`, `vdev_id`, `noa`). The latter path relies on the argument structure while iterating active mac80211 interfaces.

## Dependencies

- Includes `wmi.h` for `struct ath12k_wmi_p2p_noa_info`.
- Uses ath12k core link-vif/radio types by forward reference through included driver headers.

## Integration Points

- WMI event handlers are expected to call the vdev-id helper.
- MAC beacon/probe code consumes the `noa_data` set by the implementation.
- AP-mode P2P state is stored in the shared vif object, so the P2P API crosses WMI, MAC, and vif lifetime boundaries.

## Risks

- The API passes a borrowed firmware NOA pointer; callers must keep it valid for the duration of the update call.
- It currently exposes only update helpers, not explicit teardown; teardown depends on calling update with zero-effective NOA or vif cleanup freeing `noa_data`.

## Test/Build Signals

- Build signal: callers can include this header without circular type-definition issues.
- Runtime signal: firmware NOA events by vdev ID resolve to the expected active AP vif and update beacon-visible P2P attributes.
