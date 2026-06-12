# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/pd.c

## Purpose
This file provides the mlx5 core protection-domain allocation wrappers. Protection domains are firmware objects used by consumers such as RDMA, queues, memory keys, and steering contexts to scope access permissions.

## Important APIs/Data Structures
`mlx5_core_alloc_pd()` sends `ALLOC_PD` and returns the firmware PD number through `pdn`. `mlx5_core_dealloc_pd()` sends `DEALLOC_PD` for a previously allocated PD. Both APIs are exported symbols. The only data structures are firmware command input/output buffers sized by `MLX5_ST_SZ_DW()`.

## Control Flow
Allocation zero-initializes command buffers, sets the opcode, executes `mlx5_cmd_exec_inout()`, and extracts `pd` from the output on success. Deallocation sets the opcode and PD number, then calls `mlx5_cmd_exec_in()`.

## Dependencies
The file depends on `linux/mlx5/driver.h`, `mlx5_core.h`, firmware command opcodes, field access macros, and the mlx5 command execution layer.

## Integration Points
Any mlx5 subsystem that needs a firmware PD calls these helpers rather than constructing raw commands. HWS steering contexts, RDMA enablement, UAR/queue setup, and memory registration code typically rely on a valid PD number.

## Risks
The API is thin, so most risk is lifecycle-related: callers must deallocate exactly once after successful allocation and must not use a stale PD number after device teardown. Error paths must not read `pdn` unless allocation succeeded.

## Test/Build Signals
Build coverage requires exported symbols to match callers. Runtime validation is indirect: PD allocation failures appear as bring-up failures in subsystems that need PDs, while leaked PDs usually surface as firmware cleanup warnings or failed teardown.
