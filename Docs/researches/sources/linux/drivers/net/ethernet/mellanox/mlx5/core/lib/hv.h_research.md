# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/hv.h

## Purpose
Declares mlx5 Hyper-V configuration block access helpers behind the Hyper-V PCI interface configuration gate.

## Important APIs/Data Structures
When `CONFIG_PCI_HYPERV_INTERFACE` is enabled, the header declares read/write config functions and invalidation register/unregister functions. It uses Hyper-V's `u64 block_mask` invalidation callback shape.

## Control Flow
There is no runtime flow in the header. Compile-time gating means no declarations are provided when the Hyper-V PCI interface is disabled.

## Dependencies
Includes Linux Hyper-V and mlx5 driver headers inside the config guard.

## Integration Points
Consumed by `hv.c` and `hv_vhca.c` to abstract Hyper-V PCI config block operations from higher-level mlx5 VHCA agents.

## Risks
Unlike several other headers in this group, disabled builds do not provide stubs here. Callers must guard their use or only compile under the same config. Callback context lifetime is managed by callers.

## Test/Build Signals
Compile Hyper-V-enabled and disabled configurations to ensure callers are properly gated. Runtime behavior is validated through `hv.c` and `hv_vhca.c`.
