# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/core.h

## Purpose

This header defines the mlx5 FPGA device object, FPGA logging helpers, and lifecycle API surface. It also provides no-op inline stubs when `CONFIG_MLX5_FPGA` is disabled so the broader mlx5 driver can call FPGA lifecycle hooks unconditionally.

## Important APIs/Data Structures

- `struct mlx5_fpga_device` stores the parent `mlx5_core_dev`, FPGA error notifier blocks, protected state, last admin/operational image, and shared connection resources.
- The `conn_res` substructure stores PD number, memory key, and UAR page used by FPGA connections.
- Logging macros `mlx5_fpga_dbg()`, `mlx5_fpga_err()`, `mlx5_fpga_warn()`, `mlx5_fpga_warn_ratelimited()`, `mlx5_fpga_notice()`, and `mlx5_fpga_info()` prefix logs with FPGA context.
- Lifecycle declarations are `mlx5_fpga_init()`, `mlx5_fpga_cleanup()`, `mlx5_fpga_device_start()`, and `mlx5_fpga_device_stop()`.
- The disabled-configuration branch returns success or no-op behavior for the same lifecycle calls.

## Control Flow

This header has compile-time control flow through `#ifdef CONFIG_MLX5_FPGA`. When FPGA support is enabled, users see the real device structure and function declarations. When disabled, users see inline functions that make FPGA support inert: init and start return zero, cleanup and stop do nothing.

## Dependencies

With FPGA support enabled, it includes mlx5 EQ definitions, core mlx5 private definitions, EQ helper definitions, and `fpga/cmd.h` for FPGA status/image enums. It assumes `struct mlx5_core_dev` has an `fpga` member consumed by the implementation.

## Integration Points

`fpga/core.c` implements the lifecycle functions and owns the structure. `fpga/conn.c` uses `struct mlx5_fpga_device` and `conn_res` for QP/CQ/DMA resource setup. `fpga/sdk.c` exposes APIs that accept `struct mlx5_fpga_device *`. Higher-level mlx5 startup code can include this header without carrying separate `#ifdef` branches.

## Risks

The logging macros evaluate the FPGA device argument and dereference `mdev`, so callers must only use them with valid initialized FPGA objects. The disabled stubs make FPGA lifecycle calls look successful, so code that requires real FPGA resources must still be guarded by capability/configuration checks. Exposing `conn_res` in the public internal struct means the connection layer and core lifecycle must maintain a strict init/cleanup order.

## Test/Build Signals

Build signals should cover both `CONFIG_MLX5_FPGA=y/m` and disabled configurations. With FPGA enabled, structure users must compile against the concrete definition. With FPGA disabled, callers of lifecycle functions should link without pulling FPGA object code. Runtime signals for this header are indirect and come from `core.c` lifecycle logs and `conn.c` resource allocation.
