# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_lag.h

## Purpose
`ice_lag.h` defines the state and public API for ICE link aggregation support. It describes LAG roles, shared-resource constants, bond member lists, per-PF LAG state, deferred notifier work, and helper functions used by reset/SR-IOV paths.

## Important APIs/Data Structures
- `enum ice_lag_role` distinguishes no LAG, primary, backup, and unset roles.
- Constants encode invalid lport, primary/secondary indices and bitmasks, reset retry count, default switch profile, lport field-vector metadata ID, and metadata-buffer offset.
- `struct ice_lag_netdev_list` stores a netdev list node used for bond-member snapshots.
- `struct ice_lag` is the core state object: PF/netdev/upper netdev pointers, notifier block, bond mode/SWID/lports, bond flags, VF queue home matrix, placeholder secondary VF VSIs, recipe/rule IDs, and current role.
- `struct ice_lag_work` stores deferred netdevice notifier event data and a snapshot list for workqueue processing.
- Public functions cover init/deinit, rebuild, switchdev status, VF node movement, VF reset preparation/completion, and active-active failover.

## Control Flow
The header has no runtime flow. It defines state consumed by `ice_lag.c` and declarations used by other ICE modules.

## Dependencies
- Includes Linux `netdevice.h`.
- Depends on ICE constants such as `ICE_MAX_SRIOV_VFS` and `ICE_MAX_RSS_QS_PER_VF` from broader ICE headers.
- Uses Linux notifier and workqueue types through included kernel headers.
- References `struct ice_pf`, `struct ice_vf`, and `struct ice_vsi`.

## Integration Points
- `struct ice_lag` is attached to `struct ice_pf` as `pf->lag`.
- VF reset and scheduler code call the public movement/reset helpers.
- Netdevice notifier processing uses `struct ice_lag_work` to defer bond events to `ice_lag_wq`.
- Active-active mode relies on `q_home` and `sec_vf[]` to track VF queue placement and placeholder scheduler roots.

## Risks
- Bitfield state in `struct ice_lag` is compact but easy to desynchronize during event transitions.
- `q_home` is sized by maximum VF and RSS queue constants; assumptions about VF queue counts must match runtime limits.
- Rule and recipe IDs are raw `u16` handles and must be zeroed/freed consistently by implementation paths.
- Public reset helpers require external locking as documented in implementation comments, but the header does not enforce it.

## Test/Build Signals
- Build validation ensures all ICE constants and kernel notifier/workqueue types are visible to includers.
- Runtime validation is indirect through `ice_lag.c`: initialization, notifier event handling, VF reset paths, and switchdev bond behavior.
