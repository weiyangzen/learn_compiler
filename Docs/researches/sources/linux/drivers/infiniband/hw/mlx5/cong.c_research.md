# Research: sources/linux/drivers/infiniband/hw/mlx5/cong.c

## Purpose
`cong.c` exposes RoCE congestion-control parameters through mlx5 debugfs files. It maps human-readable debugfs entries to firmware congestion-control fields and implements read/write operations for response point, notification point, and general RoCE congestion settings.

## Important APIs/Data Structures
- Lifecycle functions are `mlx5_ib_init_cong_debugfs()` and `mlx5_ib_cleanup_cong_debugfs()`.
- `enum mlx5_ib_cong_node_type` selects firmware congestion nodes: RoCE ECN RP, RoCE ECN NP, and RoCE general.
- `mlx5_ib_dbg_cc_name[]` defines the debugfs file names.
- Bit masks such as `MLX5_IB_RP_*_ATTR`, `MLX5_IB_NP_*_ATTR`, and `MLX5_IB_GENERAL_RTT_RESP_DSCP_ATTR` select modified fields.
- `mlx5_get_cc_param_val()` and `mlx5_ib_set_cc_param_mask_val()` translate between debugfs offsets and firmware layout fields.
- `dbg_cc_fops` wires `read` and `write` to `get_param()` and `set_param()`.

## Control Flow
Initialization exits early if debugfs is unavailable, the native port device cannot be acquired, or firmware does not allow congestion query and modification. Otherwise it allocates per-port debugfs state, creates a `cc_params` directory under the mlx5 device debugfs root, and creates one file per supported congestion parameter, skipping general RTT DSCP files when RoCE general congestion support is absent.

Reads fetch the private parameter descriptor, allocate a query output buffer, acquire the native port mlx5 core device for the port, call `mlx5_cmd_query_cong_params()`, decode the requested field, and copy a decimal value to userspace. Writes copy and parse a small decimal/hex buffer, build a modify-congestion command, set the single field and field-select mask, execute the command, and return the written byte count on success. Cleanup recursively removes the debugfs subtree and frees the per-port state.

## Dependencies
The file depends on Linux debugfs and file operation APIs, mlx5 RDMA private state, `cmd.h`, mlx5 command layout macros, mlx5 core capability checks, native-port acquisition/release helpers, and congestion debug parameter enums defined outside this file.

## Integration Points
Device and port initialization code call the init/cleanup functions for each mlx5 RDMA port. The command layer provides `mlx5_cmd_query_cong_params()` and direct `mlx5_cmd_exec_in()` for modifications. Debugfs users can tune firmware RoCE congestion behavior live through the generated files.

## Risks
The mapping from enum offsets to firmware fields and field-select masks must stay aligned with `mlx5_ib_dbg_cc_name[]`; mismatches would read or modify the wrong parameter. The setter uses `dev->mdev` for modify execution after acquiring a native port mdev, so multiport/LAG behavior needs care. Debugfs writes accept unchecked firmware-range values and rely on firmware validation. Initialization intentionally does not fail the driver on debugfs setup errors, so missing files may be the only visible symptom.

## Test/Build Signals
Build signals include availability of debugfs, command wrappers, and congestion layout macros. Runtime signals include `cc_params` files appearing only when query/modify capabilities are set, successful reads for RP/NP/general parameters, writes changing firmware-visible values, skipped RTT DSCP files when RoCE general support is absent, and clean recursive removal on port/device teardown.
