# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_cmn.h

## Purpose

`dp_cmn.h` defines shared datapath state and APIs that sit above hardware-specific datapath files. Its focus is MLO/group-aware peer and vif bookkeeping, common device lifecycle, peer assignment, and per-link peer rate/RX stats helpers.

## Important APIs/Data Structures

- `MAX_DP_PEER_LIST_SIZE` sizes the common peer table to 16384 entries to accommodate ML peer IDs starting at 8192 plus expected SLO client capacity.
- `struct ath12k_dp_hw` contains the RCU peer pointer table, peer lock, and peer list used by a hardware-level datapath context.
- `struct ath12k_dp_hw_group` maps device IDs to `struct ath12k_dp *` for a hardware group.
- `struct ath12k_dp_link_vif` stores per-link vdev/TCL metadata inputs: vdev id, search type, address search flags, pdev/lmac IDs, AST fields, metadata, vdev check enable, and TX bank id.
- `struct ath12k_dp_vif` stores per-vif TX encap/key state, multicast/broadcast GSN, and an array of per-link datapath vif state.
- `struct ath12k_per_peer_tx_stats` is the common per-peer TX stats summary consumed by higher layers/debug paths.
- `struct ath12k_dp_peer_create_params` carries peer creation attributes including station pointer, MLO flag, peer id, and unicast-RA-only mode.
- `struct ath12k_dp_link_peer_rate_info` returns rate/duration/RSSI/signal information for a link peer.
- `ath12k_dp_vif_to_dp_link_vif()` indexes per-link DP vif state.
- Common APIs declare device init/deinit, hardware group assign/unassign, peer assign/unassign, rate stats read, and RX stats reset.

## Control Flow

The header defines contracts rather than logic. Common setup calls `ath12k_dp_cmn_device_init()` and `ath12k_dp_cmn_hw_group_assign()` to attach datapath state to a device and group. Peer lifecycle code uses `ath12k_dp_link_peer_assign()` and `ath12k_dp_link_peer_unassign()` to bind a station/address/vdev/link to a common datapath peer. Debug and rate-reporting paths use `ath12k_dp_link_peer_get_sta_rate_info_stats()` and `ath12k_dp_link_peer_reset_rx_stats()` after resolving peer state.

## Dependencies

- Includes `cmn_defs.h` and forward declares `struct ath12k_hw_group`.
- Uses mac80211 `ieee80211_sta`, `struct rate_info`, atomics, spinlocks, RCU annotations, and list heads through included/common headers.
- The APIs depend on `struct ath12k_dp` from `dp.h` and peer objects defined in peer/datapath headers.

## Integration Points

- `dp.c` implements the common device and hardware group assignment functions declared here.
- `debugfs_sta.c` uses `ath12k_dp_link_peer_reset_rx_stats()` and `ath12k_dp_vif_to_dp_link_vif()`.
- Vdev TX attach in `dp.c` fills `struct ath12k_dp_link_vif` fields defined here.
- Peer create/assign structures connect mac80211 station state, ath12k peer state, and datapath peer tables.

## Risks

- Per-link arrays are indexed by link id; callers must validate link ids against `ATH12K_NUM_MAX_LINKS`.
- Peer table sizing assumes ML peer ID ranges and client counts described in the comment. Firmware or product changes can invalidate this sizing.
- RCU peer pointers require correct lock/RCU discipline around reads and teardown.
- `bank_id` uses `DP_INVALID_BANK_ID` from `dp.h`; callers must handle allocation failure before transmitting.

## Test/Build Signals

- Build should verify that all declarations have matching implementations and that common files include compatible definitions of `struct ath12k_dp`.
- Runtime signals include successful peer assignment/unassignment for SLO and MLO cases, correct per-link vdev metadata setup, rate stats retrieval, and RX stats reset through debugfs.
- Lockdep can catch misuse of `peer_lock` or group assignment without the expected hardware-group mutex.
