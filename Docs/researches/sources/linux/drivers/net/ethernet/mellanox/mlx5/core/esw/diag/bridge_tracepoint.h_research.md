# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/diag/bridge_tracepoint.h

## Purpose
This header defines tracepoints for mlx5 E-Switch bridge offload events: FDB entry lifecycle, VLAN lifecycle, port lifecycle, and MDB port membership changes.

## Important APIs/Data Structures
- Event classes: `mlx5_esw_bridge_fdb_template`, `mlx5_esw_bridge_vlan_template`, `mlx5_esw_bridge_port_template`, and `mlx5_esw_bridge_mdb_port_change_template`.
- Events include FDB init/refresh/cleanup, VLAN create/cleanup, vport init/cleanup, and MDB attach/detach.
- Trace payloads extract bridge private fields such as MAC, VID, flags, vport number, owner VHCA ID, number of MDB ports, and offload status.

## Control Flow
The file is included by implementation files that call `trace_mlx5_esw_bridge_*()` at key lifecycle points. It uses the standard Linux tracepoint pattern with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `define_trace.h`.

## Dependencies
- Includes Linux tracepoint support and `../bridge_priv.h`.
- Uses `netdev_name()`, `jiffies`, and bridge private structures.
- Requires exactly one C file to define `CREATE_TRACE_POINTS` before including it; `bridge.c` does that for bridge tracepoints.

## Integration Points
- `bridge.c` emits FDB, VLAN, and port tracepoints.
- `bridge_mcast.c` emits MDB attach/detach tracepoints.
- Diagnostic users can enable these events through ftrace/perf tracing under the `mlx5` trace system.

## Risks
- Tracepoint fields dereference private pointers; callers must emit events before freeing objects but after fields are initialized.
- The `used` field is derived from `jiffies - lastuse`, so interpretation depends on lastuse maintenance.
- Changes to private structures must keep trace payload assignments in sync.

## Test/Build Signals
- Build should validate tracepoint generation with `CREATE_TRACE_POINTS`.
- Runtime tracing should show FDB/VLAN/port/MDB events during bridge offload operations.
