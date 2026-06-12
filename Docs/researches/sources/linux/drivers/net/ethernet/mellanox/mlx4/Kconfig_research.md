# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/Kconfig

## Purpose
This file defines configuration for the Mellanox ConnectX mlx4 core and Ethernet driver, including optional DCB support, debug output, and old gen2 PCI ID support.

## Important APIs/Data Structures
Key symbols are `MLX4_EN`, `MLX4_EN_DCB`, `MLX4_CORE`, `MLX4_DEBUG`, and `MLX4_CORE_GEN2`. `MLX4_EN` is a tristate Ethernet driver option that selects `PAGE_POOL` and `MLX4_CORE`; `MLX4_EN_DCB` is a bool gated by `MLX4_EN && DCB`; `MLX4_CORE` selects `AUXILIARY_BUS` and `NET_DEVLINK`.

## Control Flow
Kconfig selection flows from user-visible `MLX4_EN` to hidden `MLX4_CORE`. Optional `MLX4_EN_DCB` controls whether `en_dcb_nl.o` is added by the mlx4 Makefile. `MLX4_DEBUG` and `MLX4_CORE_GEN2` add compile-time behavior depending on core enablement.

## Dependencies
`MLX4_EN` depends on PCI, netdev/Ethernet/INET support, and optional PTP clock support. DCB support requires the kernel DCB subsystem. Core support depends on PCI and selects devlink and auxiliary bus support.

## Integration Points
The sibling Makefile maps `MLX4_CORE` to `mlx4_core.o`, `MLX4_EN` to `mlx4_en.o`, and `MLX4_EN_DCB` to `en_dcb_nl.o`. In this source subset, `cmd.c`, `cq.c`, `alloc.c`, `catas.c`, and `crdump.c` are core objects, while `en_clock.c`, `en_cq.c`, and optionally `en_dcb_nl.c` are Ethernet objects.

## Risks
Feature availability is split across symbols: DCB callbacks disappear if `MLX4_EN_DCB=n`, while PTP-related code is pulled through the Ethernet object list and depends on the PTP optional dependency. Default-y debug and gen2 options may increase build surface unless explicitly disabled.

## Test/Build Signals
Config tests should verify that `MLX4_EN` selects `MLX4_CORE`, that `MLX4_EN_DCB` is only available with DCB, and that module/tristate combinations produce `mlx4_core` and `mlx4_en` consistently. Build tests should cover both DCB enabled and disabled.
