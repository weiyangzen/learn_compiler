# Research: sources/linux/net/mac80211/mesh_sync.c

## Purpose

`mesh_sync.c` implements the mac80211 mesh synchronization operation for the neighbor offset synchronization method. It observes neighbor beacon timestamps, tracks per-peer TSF offset setpoints and clock drift, schedules deferred drift adjustment when drift is meaningful, and applies TSF corrections through driver operations.

## Important APIs and Data Structures

- `TOFFSET_MINIMUM_ADJUSTMENT`, `TOFFSET_SET_MARGIN`, and `TOFFSET_MAXIMUM_ADJUSTMENT` define local thresholds for ignoring tiny drift, biasing the setpoint to avoid overcorrection, and resetting implausible drift.
- `struct sync_method` maps a mesh synchronization method ID to `struct ieee80211_mesh_sync_ops`.
- `mesh_peer_tbtt_adjusting()` checks the peer mesh config capability bit indicating the peer is currently adjusting TBTT.
- `mesh_sync_offset_rx_bcn_presp()` processes received beacons for neighbor offset sync.
- `mesh_sync_offset_adjust_tsf()` decides whether drift should be adjusted and sets `MESH_WORK_DRIFT_ADJUST`.
- `mesh_sync_adjust_tsf()` applies the actual TSF delta using `drv_offset_tsf()` when available or `drv_get_tsf()`/`drv_set_tsf()` otherwise.
- `ieee80211_mesh_sync_ops_get()` returns the operation table for a configured sync method.

## Control Flow

The mesh sync method table exposes only `IEEE80211_SYNC_METHOD_NEIGHBOR_OFFSET`. When that method is configured, received beacon/probe-response processing can call `rx_bcn_presp`; this implementation accepts only beacons. It obtains the receive time from hardware RX timestamps when available or from current TSF as a fallback, then looks up the transmitting station under RCU.

If the peer is currently TBTT-adjusting, the frame is ignored. Otherwise the code computes `t_offset` as the transmitted beacon timestamp minus local receive time. For peers with a known setpoint, it computes clock drift as setpoint minus current offset. Large positive or negative jumps clear the known-setpoint flag to handle peer restarts or TSF resets. Otherwise the maximum observed positive drift is recorded under `sync_offset_lock`. For peers without a known setpoint, it initializes the setpoint to the current offset minus a fixed margin and marks the station offset known.

Beacon generation or mesh work calls `mesh_sync_offset_adjust_tsf()` while holding RCU. It checks the accumulated maximum drift. Values above the minimum threshold set `MESH_WORK_DRIFT_ADJUST` so a later mesh worker can make the possibly blocking driver TSF call; small drift is cleared. `mesh_sync_adjust_tsf()` then subtracts either the full accumulated drift if it is less than a small beacon-interval fraction or that fraction otherwise, updates the accumulated drift, and applies the TSF offset through driver callbacks.

## Dependencies

This file depends on `ieee80211_i.h`, `mesh.h`, `driver-ops.h`, station lookup, mesh config IE fields, RX timestamp helpers, TSF driver operations, RCU, spinlocks, and mesh work flags. It uses `ifmsh->sync_offset_lock`, `ifmsh->sync_offset_clockdrift_max`, peer `sta->mesh->t_offset` fields, and station flags such as `WLAN_STA_TOFFSET_KNOWN`.

## Integration Points

- Mesh interface configuration uses `ieee80211_mesh_sync_ops_get()` to select sync callbacks by method ID.
- Beacon RX paths pass mesh config, management frame, length, subtype, and RX status into the selected `rx_bcn_presp` operation.
- Beacon/update or mesh worker paths call the selected `adjust_tsf` operation, which sets the deferred work bit.
- Deferred mesh work calls `mesh_sync_adjust_tsf()` to perform the actual driver TSF update.
- Driver integration is through `offset_tsf` when supported, or get/set TSF fallback.

## Risks

- Fallback receive timing via `drv_get_tsf()` is only an approximation and can produce less accurate offsets than hardware RX timestamps.
- Only positive maximum drift is accumulated for adjustment; behavior depends on the neighbor offset algorithm’s setpoint choice and may not correct all relative timing cases.
- Large drift resets the setpoint instead of adjusting, which avoids peer-restart overcorrection but delays synchronization convergence.
- TSF adjustment is deferred because driver calls may block; missing mesh work scheduling after `MESH_WORK_DRIFT_ADJUST` would leave drift uncorrected.
- The method table has one supported method; callers must handle `NULL` for unsupported sync method IDs.
- Locking spans per-interface drift state and RCU station lookup; incorrect external call context could trip `WARN_ON()` checks.

## Test and Build Signals

Build signals include driver-op availability, RX timestamp helper signatures, and mesh sync ops struct compatibility. Runtime validation should cover beacon timestamp processing with and without hardware RX timestamps, ignoring probe responses, ignoring TBTT-adjusting peers, setpoint initialization, large-jump reset, small-drift suppression, deferred work-bit setting, TSF adjustment through both `offset_tsf` and get/set fallback, and lockdep checks around RCU and `sync_offset_lock`.
