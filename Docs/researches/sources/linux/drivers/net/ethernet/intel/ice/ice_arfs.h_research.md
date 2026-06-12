# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_arfs.h

## Purpose
This header defines the aRFS software state model and exposes aRFS lifecycle and flow-steering APIs, with stub implementations when `CONFIG_RFS_ACCEL` is disabled.

## Important APIs/Data Structures
- `enum ice_arfs_fltr_state` defines inactive, active, and to-delete filter states.
- `struct ice_arfs_entry` stores the Flow Director filter, hash-list linkage, UDP activation time, kernel flow ID, and current state.
- `struct ice_arfs_entry_ptr` is a temporary list node that references an aRFS entry queued for hardware add.
- `struct ice_arfs_active_fltr_cntrs` stores atomic active filter counts for TCPv4, TCPv6, UDPv4, and UDPv6.
- Public prototypes cover flow steering, init/clear/sync/remove/rebuild, CPU rmap setup, and perfect-flow usage queries.

## Control Flow
With `CONFIG_RFS_ACCEL`, callers use the real functions implemented in `ice_arfs.c`. Without it, lifecycle helpers become no-ops, CPU rmap setup returns success, flow steering returns `-EOPNOTSUPP`, and perfect-flow usage queries return false.

## Dependencies
The header includes `ice_fdir.h` for `struct ice_fdir_fltr` and Flow Director packet type enums. Function prototypes rely on netdev, skb, VSI, PF, and hardware types supplied by surrounding driver headers.

## Integration Points
`struct ice_vsi` in `ice.h` stores aRFS table and counter pointers that use these structures. Flow Director conflict checks, netdev flow-steering hooks, PF reset paths, and VSI setup/teardown code use this API.

## Risks
The disabled stubs must preserve caller expectations: most lifecycle calls are safe no-ops, while actual steering correctly reports unsupported operation. The state enum values are documented in `struct ice_arfs_entry` comments and must stay aligned with implementation logic.

## Test/Build Signals
Build signals should cover both `CONFIG_RFS_ACCEL=y` and disabled configurations. Runtime signals in enabled builds include valid flow IDs returned for supported flows and clean init/sync/clear. Disabled builds should run without allocating aRFS resources and should return `-EOPNOTSUPP` for steering.
