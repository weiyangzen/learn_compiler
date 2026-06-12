# Research: sources/linux/drivers/infiniband/hw/mlx5/devx.h

## Purpose
This header declares the mlx5 DEVX interface and defines the in-kernel object wrapper used to track userspace-created hardware objects. DEVX is the low-level uverbs command path that lets capable userspace create, query, modify, destroy, and subscribe to mlx5 hardware objects.

## Important APIs/Data Structures
- `struct devx_obj` stores the owning `mlx5_ib_dev`, encoded object id, prebuilt destroy command, flags, type-specific state, and event subscription list.
- The union in `devx_obj` carries special state for indirect mkeys, DCTs, CQs, and flow-counter bulk size.
- `MLX5_MAX_DESTROY_INBOX_SIZE_DW` sizes the saved destroy inbox.
- `mlx5_ib_devx_create()` and `mlx5_ib_devx_destroy()` create/destroy firmware user contexts.
- `mlx5_ib_devx_init()` and `mlx5_ib_devx_cleanup()` set up global DEVX event handling for a device.
- `mlx5_ib_ufile_hw_cleanup()` accelerates hardware cleanup for user files during teardown.
- When `CONFIG_INFINIBAND_USER_ACCESS` is disabled, stubs return unsupported or no-op behavior.

## Control Flow
The header itself has no executable flow except configuration-dependent inline stubs. With user access enabled, callers reach the full implementation in `devx.c`; otherwise DEVX creation returns `-EOPNOTSUPP`, init succeeds as a no-op, and cleanup routines do nothing.

## Dependencies
It includes `mlx5_ib.h` and uses mlx5 core objects such as `mlx5_core_dct`, `mlx5_core_cq`, and `mlx5_ib_mkey`. The exported functions are meaningful only with RDMA user access support.

## Integration Points
`devx_obj` is referenced by flow steering code when a DEVX object is used as a destination or flow counter. Device initialization and user-context creation code call the exported DEVX lifecycle helpers. User-file teardown calls `mlx5_ib_ufile_hw_cleanup()` before generic uverbs cleanup.

## Risks
The stored destroy inbox must be large enough for every tracked object destroy command; the implementation warns if it exceeds `MLX5_MAX_DESTROY_INBOX_SIZE_DW`. Consumers must respect the config stubs and avoid assuming DEVX exists when user access is disabled. Object flags determine specialized cleanup paths, so new object types need careful extension of the union and destroy logic.

## Test/Build Signals
Builds with and without `CONFIG_INFINIBAND_USER_ACCESS` should both compile. DEVX-enabled tests should create and destroy DEVX objects, subscribe to object events, and confirm flow steering code can recognize DEVX TIR, flow-table, and flow-counter objects.
