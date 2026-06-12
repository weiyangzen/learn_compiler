# Research: sources/linux/drivers/vdpa/mlx5/core/mlx5_vdpa.h

## Purpose
`mlx5_vdpa.h` is the shared core header for mlx5 vDPA support. It defines common device, resource, memory-region, control-virtqueue, async-command, and logging interfaces used by mlx5 net and core source files.

## Important APIs/data structures
`struct mlx5_vdpa_direct_mr` represents a direct memory key over a contiguous IOTLB span with scatter-gather backing. `struct mlx5_vdpa_mr` represents an indirect or DMA memory region with direct descendants, IOTLB copy, refcount, and lifecycle lists. `struct mlx5_vdpa_resources` stores protection domain, UAR, kick mapping, UID, null mkey, and validity. `struct mlx5_control_vq` stores vringh state, IOTLB, addresses, callbacks, and counters for the control virtqueue. `struct mlx5_vdpa_dev` embeds the vDPA device and joins mlx5 core, resources, MR state, features, status, workqueue, and async command context.

## Control flow
The header has no executable control flow, but its prototypes define the cross-file lifecycle: resource allocation/free, TIS/RQT/TIR/mkey commands, MR create/update/reset/cleanup, CVQ IOTLB updates, and async command execution. Group and address-space enums define how data queues, control queue, and descriptor groups map to ASIDs.

## Dependencies
The header depends on Ethernet definitions, `vringh`, vDPA core, and mlx5 core driver APIs. It is included by `mr.c`, `resources.c`, `mlx5_vnet.c`, and `debug.c` through the configured include path.

## Integration points
The file is the contract between mlx5 net logic and shared core helpers. `mlx5_vdpa_dev` is embedded in `struct mlx5_vdpa_net` from `mlx5_vnet.h`, while the MR and resource helpers operate on the same base object.

## Risks
Reference counts and MR list fields must be used consistently across `mr.c` and `mlx5_vnet.c` to avoid destroying mkeys still referenced by firmware virtqueues. Group-to-ASID mappings affect both data and control queue IOTLB visibility. Logging macros dereference `mdev->device`, so callers need initialized `mdev`.

## Test/build signals
Build signals include all mlx5 vDPA objects compiling against the same definitions. Runtime signals include successful resource allocation, MR creation, CVQ operation, async command completion, and vDPA net device lifecycle using the shared structures.
