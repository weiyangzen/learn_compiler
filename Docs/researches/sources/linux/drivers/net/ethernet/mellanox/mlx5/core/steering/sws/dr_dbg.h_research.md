# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_dbg.h

## Purpose
`dr_dbg.h` declares shared debug dump structures and hooks for SWS steering debugfs support. It defines buffer sizing, dump state values, and the domain dump-info payload used by `dr_dbg.c` and domain/table/rule code.

## Important APIs and Data Structures
- `MLX5DR_DEBUG_DUMP_BUFF_SIZE` sets each dump buffer to 64 MiB.
- `MLX5DR_DEBUG_DUMP_BUFF_LENGTH` sets per-record temporary formatting length to 512 bytes.
- Dump states are `MLX5DR_DEBUG_DUMP_STATE_FREE` and `MLX5DR_DEBUG_DUMP_STATE_IN_PROGRESS`.
- `struct mlx5dr_dbg_dump_buff` stores one buffer, current index, and list node.
- `struct mlx5dr_dbg_dump_info` stores mutex, debugfs dentries, active dump data, and atomic state.
- Function declarations cover dump init/uninit and table/rule list hooks.

## Control Flow
Domain creation initializes `mlx5dr_dbg_dump_info` through `mlx5dr_dbg_init_dump()`. Table and rule lifecycle code updates debug lists using the declared hooks. Domain destruction removes debugfs and destroys mutex state through `mlx5dr_dbg_uninit_dump()`.

## Dependencies
- Depends on Linux `list_head`, `mutex`, `dentry`, and `atomic_t` declarations via surrounding includes.
- Implemented by `dr_dbg.c`.

## Integration Points
- Embedded in `struct mlx5dr_domain` as dump state.
- Used by table/rule modules to keep debug dump traversal lists current.
- The buffer size constants control memory behavior of the seq_file dump implementation.

## Risks
- Large static buffer size can cause high transient memory use during dumps.
- The header exposes state constants but not higher-level locking rules; callers must follow `dr_dbg.c` expectations.
- Missing hook calls in table/rule lifecycle code lead to incomplete or stale dump output.

## Test and Build Signals
- Build should catch declaration drift with `dr_dbg.c`.
- Debugfs tests should verify state returns to free after successful and failed dump reads.
