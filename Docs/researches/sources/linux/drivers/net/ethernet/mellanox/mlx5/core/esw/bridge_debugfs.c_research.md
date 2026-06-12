# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_debugfs.c

## Purpose
This file exposes bridge offload FDB state through debugfs for diagnostics. Each offloaded bridge gets an `fdb` seq_file showing device, MAC, VLAN, packet/byte counters, last use, and flags.

## Important APIs/Data Structures
- `mlx5_esw_bridge_debugfs_offloads_init()` / `_cleanup()` create/remove the top-level `bridge` debugfs directory under the eswitch root.
- `mlx5_esw_bridge_debugfs_init()` / `_cleanup()` create/remove per-bridge directories and the `fdb` file.
- Seq operations iterate `bridge->fdb_list`.
- `mlx5_fc_query_cached_raw()` reads cached flow-counter state from each FDB entry.

## Control Flow
Opening the seq file locks RTNL in `start()`, emits a header for `SEQ_START_TOKEN`, then iterates the bridge FDB list. `show()` formats one FDB entry per line. `stop()` releases RTNL. Cleanup removes debugfs recursively.

## Dependencies
- Depends on Linux debugfs and seq_file helpers.
- Uses private bridge structures from `bridge_priv.h`.
- Requires FDB entries and counters created by `bridge.c`.

## Integration Points
- Called when a bridge object is created/destroyed in `bridge.c`.
- Offloads debugfs root is initialized from bridge offload lifecycle.
- Provides observability for FDB ageing and hit-counter behavior.

## Risks
- RTNL locking protects FDB list traversal; callers that mutate bridge state without RTNL would race debugfs iteration.
- Debugfs creation is optional; all functions must tolerate missing root directories.
- Counter values are cached, so debugfs output may lag hardware.

## Test/Build Signals
- Build with debugfs enabled.
- Runtime check: after bridge offload, `/sys/kernel/debug/.../bridge/<br>/fdb` should show header and FDB rows.
- Exercise FDB add/remove while reading debugfs to validate locking.
