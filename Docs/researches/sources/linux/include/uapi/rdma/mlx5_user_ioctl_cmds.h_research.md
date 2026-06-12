# Research: sources/linux/include/uapi/rdma/mlx5_user_ioctl_cmds.h

## Purpose
Defines mlx5 driver-specific object, method, and attribute IDs for the modern RDMA uverbs ioctl framework. It covers device memory, DevX command objects, event FDs, VAR/UAR/PP objects, flow matchers, steering anchors, mlx5 flow operations, PD query, query-port, and data-direct sysfs path retrieval.

## Important APIs/Data Structures
- Enums allocate mlx5-specific methods and attributes using `UVERBS_ID_NS_SHIFT` and `UVERBS_ID_DRIVER_NS_WITH_UHW`.
- `enum mlx5_ib_objects` lists driver objects such as `DEVX`, `DEVX_OBJ`, `DEVX_UMEM`, `FLOW_MATCHER`, async command/event FDs, `VAR`, `PP`, `UAR`, and `STEERING_ANCHOR`.
- `struct mlx5_ib_match_params` and `MLX5_IB_DW_MATCH_PARAM` define match-parameter payload size for flow matching.
- Flow enums define matcher creation, flow create/destroy, flow actions for modify-header and packet-reformat, and flow table/type flags.

## Control Flow
- User space sends `RDMA_VERBS_IOCTL` commands with mlx5 object/method IDs and the attributes enumerated here; the kernel routes them to mlx5_ib handlers.
- DevX flows create objects, issue raw command input/output buffers, optionally use async command/event FDs, and manage UMEM handles.
- Flow steering flows create a matcher, create flows with match values/actions/counters, then destroy handles when no longer needed.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/ib_user_ioctl_cmds.h>`.

## Integration Points
- Complements `mlx5-abi.h` and `mlx5_user_ioctl_verbs.h` by assigning numeric ioctl schema IDs.
- Used by mlx5 rdma-core DevX and flow-steering APIs to reach provider-specific kernel functionality.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Every enum value is an ABI command schema; reordering changes user/kernel interpretation of attributes.
- DevX exposes low-level device commands, so validation and privilege checks are critical outside this header.

## Test/Build Signals
- Build signal is mlx5 provider/kernel code compiling with matching object and attribute IDs.
- Runtime signals are successful DevX object creation/query/modify/destroy, UMEM registration, async FD delivery, and flow matcher/flow lifecycle tests.

