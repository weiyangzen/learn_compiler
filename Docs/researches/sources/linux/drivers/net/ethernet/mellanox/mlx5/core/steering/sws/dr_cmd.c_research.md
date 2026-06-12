# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_cmd.c

## Purpose
`dr_cmd.c` is the SWS command-adapter layer for mlx5 firmware commands. It packages queries and object operations for vports, capabilities, flow tables, flow groups, FTEs, modify headers, packet reformat contexts, definers, GIDs, samplers, and header-modify arguments.

## Important APIs and Data Structures
- Capability/query APIs include `mlx5dr_cmd_query_device()`, `mlx5dr_cmd_query_esw_caps()`, `mlx5dr_cmd_query_esw_vport_context()`, `mlx5dr_cmd_query_gvmi()`, `mlx5dr_cmd_query_flow_table()`, `mlx5dr_cmd_query_flow_sampler()`, and `mlx5dr_cmd_query_gid()`.
- Object lifecycle APIs include flow table/group create/destroy, modify-header allocate/deallocate, packet reformat create/destroy, definer create/destroy, and modify-header argument create/destroy.
- FTE programming APIs are `mlx5dr_cmd_set_fte()`, `mlx5dr_cmd_set_fte_modify_and_vport()`, and `mlx5dr_cmd_del_flow_table_entry()`.
- `mlx5dr_cmd_sync_steering()` synchronizes hardware access to steering memory.

## Control Flow
Most functions allocate or stack-initialize an input command buffer, set PRM fields with `MLX5_SET`/`MLX5_SET64`, execute the command, extract output fields with `MLX5_GET`/`MLX5_GET64`, and free dynamic input buffers. `mlx5dr_cmd_set_fte()` additionally computes whether extended destinations are required, serializes actions, packet reformat IDs, modify-header IDs, VLANs, match values, destinations, and counters into one set-FTE command.

## Dependencies
- Includes `dr_types.h` and `eswitch.h`.
- Uses mlx5 command execution helpers `mlx5_cmd_exec*()`, core capability macros, vport VHCA lookup, and general object command layouts.
- Depends on flow steering destination/action structures shared with DR action and firmware helper code.

## Integration Points
- `dr_domain.c` uses capability and vport queries during domain creation.
- `dr_action.c` uses sampler, reformat, modify-header, definer, flow-table query, and header-modify argument commands.
- `dr_fw.c` uses flow table/group/FTE/modify-header commands to build helper firmware tables.
- `dr_icm_pool.c` relies on `mlx5dr_cmd_sync_steering()` before reusing hot ICM memory.

## Risks
- PRM field packing is fragile; table type, object type, and destination format mistakes can program hardware incorrectly.
- Extended destination support is conditional on firmware caps and number of encapsulated destinations.
- Some destroy helpers ignore firmware command errors, which is common for teardown but can hide leaks.
- `mlx5dr_cmd_sync_steering()` intentionally returns success during internal error state, so callers must understand fast teardown semantics.

## Test and Build Signals
- Build should catch PRM struct field name drift and command opcode changes.
- Firmware integration tests should cover flow-table create/query/destroy, set-FTE with counters and multiple destination types, modify-header lifecycle, packet reformat lifecycle, and definer lifecycle.
- Capability tests should cover RoCE enabled/disabled, flex parser capability variants, and extended-destination limits.
