# Research: sources/linux/drivers/vdpa/mlx5/core/resources.c

## Purpose
`resources.c` owns shared mlx5 vDPA hardware resources and command wrappers. It allocates protection domains, user contexts, UAR/kick mappings, null mkeys, control-vq IOTLB state, TIS/RQT/TIR/mkey objects, transport domains, and async command batches.

## Important APIs/data structures
`struct mlx5_vdpa_resources` stores the allocated PD, UAR, kick BAR mapping, UID, null mkey, and validity flag. `struct mlx5_vdpa_async_cmd` tracks one asynchronous mlx5 command. Exported helpers include `mlx5_vdpa_alloc_resources()`, `mlx5_vdpa_free_resources()`, `mlx5_vdpa_create_tis()`, `mlx5_vdpa_create_rqt()`, `mlx5_vdpa_modify_rqt()`, `mlx5_vdpa_create_tir()`, `mlx5_vdpa_alloc_transport_domain()`, `mlx5_vdpa_create_mkey()`, and `mlx5_vdpa_exec_async_cmds()`.

## Control flow
Resource allocation obtains a UAR page, creates a user context when needed, allocates a PD, queries the null mkey, maps the firmware doorbell/kick page from the mlx5 BAR, initializes the control virtqueue IOTLB and vringh mapping, and marks resources valid. Failure unwinds in reverse order. Resource free releases CVQ IOTLB, kick mapping, PD, user context, and UAR. Async command execution initializes completions, issues commands with `mlx5_cmd_exec_cb()`, waits when throttled by its own commands, falls back to synchronous execution when externally busy, and waits for all issued callbacks.

## Dependencies
The file depends on mlx5 core command APIs, UAR allocation, IOVA/vhost IOTLB and vringh APIs, MMIO mapping, and command layouts for PD, UCTX, TIS, RQT, TIR, transport domain, mkey, and special context operations.

## Integration points
`mlx5_vnet.c` calls resource helpers during vDPA device add, fixed resource allocation, queue steering setup, and free. `mr.c` calls mkey helpers and async command batching to create and destroy direct memory keys.

## Risks
Allocation ordering is strict; missing an unwind step leaks mlx5 firmware objects or mapped IO memory. `create_uctx()` returns success without setting UID on devices supporting `umem_uid_0`, so callers must treat UID zero as valid. Async command fallback and completion ordering must avoid leaving commands unobserved. `mlx5_vdpa_free_resources()` is tolerant of uninitialized resources but depends on `valid` being updated only after full success.

## Test/build signals
Build signals include successful compilation with mlx5 command definitions. Runtime signals include successful vDPA resource allocation, usable kick mapping, control-vq IOTLB initialization, TIS/RQT/TIR/mkey command success, clean reverse teardown, and async command batches completing without leaked completions.
