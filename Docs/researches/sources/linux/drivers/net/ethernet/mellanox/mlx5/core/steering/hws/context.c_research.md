# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.c

## Purpose
`context.c` implements HWS context lifecycle and capability gating. It queries device capabilities, validates HWS requirements, allocates PD/caches/pools/send queues/action STE pools, registers debug dumps, and tears everything down in reverse order.

## Important APIs and Data Structures
- `mlx5hws_context_cap_dynamic_reparse()` checks whether dynamic reparse by STC is supported.
- `mlx5hws_context_get_reparse_mode()` selects dynamic no-reparse-at-RTC mode when possible, otherwise static always-reparse mode.
- `hws_context_pools_init()` initializes pattern and definer caches and creates the FDB STC pool.
- `hws_context_check_hws_supp()` validates required caps and sets `MLX5HWS_CONTEXT_FLAG_HWS_SUPPORT`.
- `hws_context_init_hws()` initializes PD, pools, BWC support, send queues, action STE pools, and table list.
- `mlx5hws_context_open()` allocates the context, initializes locks/xarrays/caps/vports/HWS resources, and registers debugfs.
- `mlx5hws_context_close()` unregisters debugfs and releases HWS, vport, caps, xarray, lock, and context memory.
- `mlx5hws_context_set_peer()` stores peer contexts by VHCA ID under `ctrl_lock`.

## Control Flow
Open starts with heap allocation and core field initialization, then capability query, vport setup, HWS setup, and debug setup. If any step fails, it unwinds only resources already initialized. HWS setup first checks support; unsupported devices return a context without HWS resources rather than failing open. Supported setup allocates a private PD, initializes caches and STC pool, marks BWC support, opens send queues, initializes action STE pools, and initializes the table list.

Close removes debugfs first, then uninitializes HWS resources only if HWS support was set, releases vports, frees caps, destroys xarray and mutex, and frees the context.

## Dependencies
The file depends on command capability query, vport init/uninit, pool creation/destruction, pattern and definer caches, send queue open/close, action STE pool init/uninit, debug init/uninit, PD allocation, and capability bit helpers.

## Integration Points
All HWS objects are rooted in the context. Action STE pools, BWC send queues, definer cache, pattern cache, STC pool, and debug dumps are made available here. `mlx5hws_context_set_peer()` supports source GVMI resolution in definer tag generation.

## Risks
- HWS unsupported is not an open failure; callers must check support flags.
- The required caps are strict: WQE-based update, eswitch manager, reparse, 8DW STE, hash/offset update modes, and select definer support.
- Setting BWC support before send queues/action STE pools means unwind paths must clear resources by teardown rather than relying on flags.
- Peer xarray storage failure only warns, which can later make source-vhca matches resolve to invalid tags.

## Test/Build Signals
Signals include context open on devices with and without HWS caps, clean unwind on injected failures at caps/vports/PD/pools/queues/action-STE init, correct reparse mode selection, BWC support flag presence after successful HWS setup, and leak-free context close.
