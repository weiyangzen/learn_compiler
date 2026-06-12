# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/Makefile

## Purpose
This Makefile defines the object composition for the mlx4 core driver and mlx4 Ethernet driver.

## Important APIs/Data Structures
`obj-$(CONFIG_MLX4_CORE) += mlx4_core.o` creates the core module from `mlx4_core-y`. The listed core objects include `alloc.o`, `catas.o`, `cmd.o`, `cq.o`, `crdump.o`, and many other mlx4 subsystems. `obj-$(CONFIG_MLX4_EN) += mlx4_en.o` creates the Ethernet module from `mlx4_en-y`, including `en_cq.o` and `en_clock.o`. `mlx4_en-$(CONFIG_MLX4_EN_DCB) += en_dcb_nl.o` conditionally adds DCB netlink support.

## Control Flow
Build control flow follows config symbols from `mlx4/Kconfig`: core objects build when `MLX4_CORE` is set, Ethernet objects build when `MLX4_EN` is set, and DCB code is appended only when `MLX4_EN_DCB=y`.

## Dependencies
This file depends on Kconfig symbol selection and on all named object files compiling with compatible internal headers. The core object list provides services consumed by the Ethernet object list, such as command mailboxes, CQ allocation, and hardware queue resources.

## Integration Points
The file ties together the listed research files: `alloc.c`, `catas.c`, `cmd.c`, `cq.c`, and `crdump.c` are part of `mlx4_core.o`; `en_clock.c` and `en_cq.c` are always part of `mlx4_en.o`; `en_dcb_nl.c` is conditional on DCB.

## Risks
Object lists must remain aligned with symbol references. If an Ethernet file calls a core helper, `MLX4_EN` must continue selecting `MLX4_CORE` in Kconfig. Conditional DCB symbols such as `mlx4_en_dcbnl_ops` must only be referenced when `en_dcb_nl.o` is included or suitable alternatives exist.

## Test/Build Signals
Build with `CONFIG_MLX4_CORE=m`, `CONFIG_MLX4_EN=m`, and both values of `CONFIG_MLX4_EN_DCB` to verify object composition. Link errors are the primary signal for missing objects or stale references.
