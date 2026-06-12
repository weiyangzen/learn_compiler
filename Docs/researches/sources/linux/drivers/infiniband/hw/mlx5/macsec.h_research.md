# Research: sources/linux/drivers/infiniband/hw/mlx5/macsec.h

## Purpose

`macsec.h` declares the mlx5 RoCE MACsec integration hooks used by the RDMA driver and provides no-op inline fallbacks when MACsec support is not compiled in.

## Important APIs and Data Structures

- `struct mlx5_reserved_gids` is forward-declared for per-port MACsec reserved GID tracking in `struct mlx5_ib_port`.
- `mlx5r_add_gid_macsec_operations()` and `mlx5r_del_gid_macsec_operations()` wrap RoCE GID add/delete side effects for MACsec offload.
- `mlx5r_macsec_init_gids_and_devlist()` and `mlx5r_macsec_dealloc_gids()` manage driver MACsec state allocation and teardown.
- `mlx5r_macsec_event_register()` and `mlx5r_macsec_event_unregister()` attach and detach from MACsec SA event notifications.

## Control Flow

With `CONFIG_MLX5_MACSEC`, the declarations resolve to `macsec.c`. Without it, the add/init helpers return 0 and the delete/dealloc/event helpers do nothing. This lets `main.c` call MACsec hooks unconditionally from GID, init, cleanup, and notifier paths.

## Dependencies

The header includes `<net/macsec.h>`, `<rdma/ib_cache.h>`, `<rdma/ib_addr.h>`, and `mlx5_ib.h`. The implementation side depends on `struct ib_gid_attr` and `struct mlx5_ib_dev`.

## Integration Points

`mlx5_ib.h` includes this header so `struct mlx5_ib_port` can hold `reserved_gids` only under `CONFIG_MLX5_MACSEC`. `main.c` includes it directly for init, cleanup, GID, and event registration calls. This header is the compile-time boundary that keeps the rest of mlx5 RDMA independent of MACsec implementation details.

## Risks

The no-op fallbacks mean builds without `CONFIG_MLX5_MACSEC` silently skip all MACsec RoCE rule programming. That is intentional, but tests must distinguish "compiled out" from runtime unsupported capability. Because `mlx5_ib.h` and `macsec.h` include each other through guarded declarations, include-order changes should be made carefully.

## Test and Build Signals

The primary build signal is that both MACsec-enabled and MACsec-disabled configurations compile. In disabled builds, unconditional calls from `main.c` should optimize to no-ops. In enabled builds, prototypes must match `macsec.c`, and `struct mlx5_ib_port` must be able to store per-port reserved GID state.
