# Research: sources/linux/include/linux/mlx5/mpfs.h

## Purpose

This header exposes the mlx5 MPFS MAC steering registration interface. MPFS support lets mlx5 consumers add or delete MAC addresses from the device's multi-port forwarding/steering facility when the feature is configured.

## Important APIs/Data Structures

- `struct mlx5_core_dev` is forward-declared as the target device handle.
- `mlx5_mpfs_add_mac(struct mlx5_core_dev *dev, u8 *mac)` registers a MAC address with MPFS when `CONFIG_MLX5_MPFS` is enabled.
- `mlx5_mpfs_del_mac(struct mlx5_core_dev *dev, u8 *mac)` removes a MAC address when the feature is enabled.
- When `CONFIG_MLX5_MPFS` is disabled, both APIs are static inline stubs returning `0`.

## Control Flow

The control path is compile-time selected. With MPFS enabled, calls dispatch to real out-of-line implementations. With MPFS disabled, callers can still invoke the APIs unconditionally and receive success without doing hardware work. The API shape suggests a simple add/delete pairing around a MAC address lifetime.

## Dependencies

The file depends on kernel `u8` type availability and on `CONFIG_MLX5_MPFS`. It deliberately avoids including the full mlx5 core device definition by forward-declaring `struct mlx5_core_dev`.

## Integration Points

Callers in mlx5 Ethernet, eswitch, or representor paths can use this header to register MAC addresses without open-coding `#ifdef CONFIG_MLX5_MPFS`. The stubs preserve source compatibility for builds that do not include MPFS support.

## Risks

Because disabled-feature stubs return success, callers must not interpret success as proof that hardware steering changed. The MAC pointer is mutable (`u8 *`) rather than `const u8 *`, so implementations and callers must avoid unintended modification. Add/delete imbalance can leave stale MPFS state when the real feature is enabled.

## Test/Build Signals

Builds with and without `CONFIG_MLX5_MPFS` should both compile. Feature-enabled tests should verify add/delete error propagation and duplicate/removal behavior. Feature-disabled tests should confirm callers tolerate no-op success and do not require observable hardware state.
