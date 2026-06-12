# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.h

## Purpose
`context.h` declares the HWS context object, feature flags, shared resource containers, debug metadata, vport metadata, and reparse helper APIs. It is the central state contract for the HWS subsystem.

## Important APIs and Data Structures
- `enum mlx5hws_context_flags` tracks HWS support, private PD ownership, BWC support, and native support.
- `enum mlx5hws_context_shared_stc_type` indexes shared STCs for decap-L3 and double-pop actions.
- `struct mlx5hws_context_common_res` stores default STCs, shared STCs, and a default miss table.
- `struct mlx5hws_context_debug_info` stores debugfs dentries.
- `struct mlx5hws_context_vports` stores eswitch manager/uplink GVMI and vport-to-GVMI xarray.
- `struct mlx5hws_context` owns the mlx5 device, capabilities, PD, STC pool, action STE pools, delayed cleanup, common resources, pattern/definer caches, control lock, send queues, BWC queue locks, table list, debug info, peer contexts, and vports.
- Inline helpers test BWC and native support flags. Public helpers expose dynamic reparse capability and selected reparse mode.

## Control Flow
The context is opened by implementation code that allocates and initializes this structure, fills capabilities, initializes pools/queues/caches, and registers debug dumps. Closing reverses those resources. Callers use flags to decide whether HWS/BWC/native APIs are supported.

## Dependencies
The header depends on mlx5 core device types, HWS command caps, pools, actions, send engines, debugfs, xarray, mutexes, delayed work, and table lists.

## Integration Points
Every listed implementation file touches the context either for caps, pools, locks, queues, debug, command execution, or vports. BWC queue mapping and action STE pool cleanup depend directly on context fields.

## Risks
- Many fields have distinct lock domains: `ctrl_lock`, per-BWC-queue locks, action STE pool locks, and xarray access must not be confused.
- Flags are feature gates; setting BWC support without all required resources would expose unusable APIs.
- Shared resource refcounts are protected by `ctrl_lock`, which callers must honor.
- The context owns delayed work and debugfs entries, so teardown order matters.

## Test/Build Signals
Signals include context open/close on supported and unsupported devices, correct flags after capability checks, no delayed-work use after close, debugfs file creation/removal, BWC queue lock allocation, action STE cleanup scheduling, and vport/peer context lookup behavior.
