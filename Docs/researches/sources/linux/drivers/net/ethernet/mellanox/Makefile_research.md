# Research: sources/linux/drivers/net/ethernet/mellanox/Makefile

## Purpose
This Makefile wires top-level Mellanox Ethernet driver config symbols to their subdirectories.

## Important APIs/Data Structures
The important build variables are `obj-$(CONFIG_MLX4_CORE)`, `obj-$(CONFIG_MLX5_CORE)`, `obj-$(CONFIG_MLXSW_CORE)`, `obj-$(CONFIG_MLXFW)`, and `obj-$(CONFIG_MLXBF_GIGE)`. Each adds a subdirectory when its corresponding Kconfig symbol is selected.

## Control Flow
Kernel build control flow is declarative: selected config symbols cause recursive descent into `mlx4/`, `mlx5/core/`, `mlxsw/`, `mlxfw/`, or `mlxbf_gige/`. Unselected symbols contribute no objects from those directories.

## Dependencies
This file depends on Kconfig producing the `CONFIG_*` symbols. In this work item, `mlx4/Kconfig` defines `MLX4_CORE`, and `mlx4/Makefile` expands it into the core object list.

## Integration Points
The file is paired with `mellanox/Kconfig`, which exposes the child driver options. It integrates directly with `mlx4/Makefile`: `CONFIG_MLX4_CORE` includes the mlx4 directory, and `CONFIG_MLX4_EN` inside that directory builds the Ethernet client module.

## Risks
The Makefile must stay synchronized with child Kconfig names and directory locations. A symbol rename or directory move would silently omit driver objects. `MLX4_EN` alone does not appear at this level; it relies on `MLX4_CORE` selecting the directory before the nested Makefile can build `mlx4_en.o`.

## Test/Build Signals
Useful signals are `make oldconfig` visibility of child symbols and build logs showing descent into the expected Mellanox subdirectories. For mlx4, enabling `CONFIG_MLX4_EN` should select `CONFIG_MLX4_CORE`, causing this file to include `mlx4/`.
