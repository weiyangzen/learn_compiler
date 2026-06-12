# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/mcg.c

## Purpose
This file provides simple mlx5 firmware command wrappers for attaching and detaching queue pairs to InfiniBand multicast groups.

## Important APIs/Data Structures
The exported functions are `mlx5_core_attach_mcg(struct mlx5_core_dev *dev, union ib_gid *mgid, u32 qpn)` and `mlx5_core_detach_mcg(...)`. They build command input buffers for `ATTACH_TO_MCG` and `DETACH_FROM_MCG`, set the QPN, and copy the multicast GID.

## Control Flow
Each function zero-initializes the firmware command input, fills opcode and QPN, copies the `union ib_gid` into the command's multicast GID field, and submits the command with `mlx5_cmd_exec_in`. The return value is the firmware command status.

## Dependencies
The file depends on mlx5 command execution, mlx5 IFC command layouts, RDMA `union ib_gid`, and `mlx5_core.h` logging/driver definitions.

## Integration Points
RDMA and InfiniBand mlx5 users call these exports when joining or leaving multicast groups for QPs.

## Risks
There is no local validation of QPN or GID; correctness depends on callers and firmware. Command failures propagate directly and must be handled by RDMA users.

## Test/Build Signals
Build requires RDMA verbs headers. Runtime tests should join and leave multicast groups, verify firmware errors propagate for invalid QPN/GID, and ensure detach is called for previously attached groups.
