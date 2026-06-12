# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/Kconfig

## Purpose

This Kconfig file defines build-time configuration symbols for the mlx5 core driver and related mlx5 Ethernet, offload, steering, subfunction, DPLL, and acceleration features. It expresses which kernel subsystems are required or selected for each mlx5 feature and provides user-visible help for configurable options.

## Important APIs and Data Structures

This is not C code, so its primary interface is Kconfig symbols:

- `MLX5_CORE`: tristate core driver for Mellanox/NVIDIA ConnectX-generation adapters. It depends on PCI and optional subsystem compatibility conditions and selects `AUXILIARY_BUS` and `NET_DEVLINK`.
- `MLX5_CORE_EN`: Ethernet support, dependent on networking and `MLX5_CORE`, selecting page pool and DIM infrastructure.
- Feature booleans: `MLX5_EN_ARFS`, `MLX5_EN_RXNFC`, `MLX5_MPFS`, `MLX5_ESWITCH`, `MLX5_BRIDGE`, `MLX5_CLS_ACT`, `MLX5_TC_CT`, `MLX5_TC_SAMPLE`, `MLX5_CORE_EN_DCB`, `MLX5_CORE_IPOIB`, `MLX5_MACSEC`, `MLX5_EN_IPSEC`, `MLX5_EN_TLS`, `MLX5_SW_STEERING`, `MLX5_HW_STEERING`, `MLX5_SF`, `MLX5_SF_MANAGER`, and `MLX5_EN_PSP`.
- `MLX5_FPGA`: Innova FPGA support built into `mlx5_core` when enabled.
- `MLX5_DPLL`: tristate DPLL support, producing a separate DPLL object in the Makefile.

## Control Flow

Kconfig evaluation determines which symbols are visible and selectable based on dependencies. The base path is `MLX5_CORE`; most network features depend either directly on it or on `MLX5_CORE_EN`. `MLX5_ESWITCH` unlocks switchdev/SR-IOV offload-related features, which in turn unlock bridge and classifier/action support. TC connection tracking and sample offloads depend on classifier/action support and their respective kernel subsystems.

Steering options are split between software-managed steering (`MLX5_SW_STEERING`) and hardware-managed steering (`MLX5_HW_STEERING`), both depending on Ethernet and E-Switch support. Subfunction manager support is automatically enabled when subfunctions and E-Switch are enabled.

Accelerations such as MACsec, IPsec, TLS, and PSP are gated by both mlx5 Ethernet support and the corresponding kernel crypto/protocol subsystem.

## Dependencies

The file references kernel subsystems including PCI, auxiliary bus, devlink, PTP, HWMON, page pool, DIM, RFS acceleration, switchdev, bridge, TC actions, netfilter flow table, connection tracking action, psample, DCB, MACsec, XFRM/ESP offload, TLS device support, CRC32, DPLL, and PSP.

Some dependencies use optional-subsystem patterns such as `MLXFW || !MLXFW` and `HWMON || !HWMON`, allowing mlx5 to coexist with optional components whether they are enabled or not.

## Integration Points

The symbols in this file are consumed by `sources/linux/drivers/net/ethernet/mellanox/mlx5/core/Makefile`, which adds object files to `mlx5_core.o` or separate targets based on these configuration values. They also control preprocessor conditionals across the broader mlx5 source tree, though this report only evaluates the listed file.

`MLX5_CORE`, `MLX5_CORE_EN`, `MLX5_ESWITCH`, and the steering/offload flags are the main integration levers for deciding which code paths are compiled.

## Risks

Kconfig dependency mistakes can produce impossible build combinations, hidden features, or objects compiled without required subsystem APIs. The `default y` feature flags are convenient but increase build surface once dependencies are met. Module/built-in interactions are important for TLS and psample constraints, where the file explicitly prevents unsupported link combinations.

Typos in help text do not affect builds, but unclear help can mislead configuration decisions. Symbols with no prompt, such as `MLX5_BRIDGE` and `MLX5_SF_MANAGER`, rely on dependencies and defaults rather than direct user selection.

## Test and Build Signals

Useful signals are matrix builds with `MLX5_CORE=y`, `MLX5_CORE=m`, and disabled optional subsystems; Ethernet-only builds; E-Switch and TC offload builds; TLS/IPsec/MACsec/PSP combinations; and DPLL as built-in or module. `make oldconfig`, `make menuconfig`, and allmodconfig/allnoconfig-style builds can expose dependency or link failures.
