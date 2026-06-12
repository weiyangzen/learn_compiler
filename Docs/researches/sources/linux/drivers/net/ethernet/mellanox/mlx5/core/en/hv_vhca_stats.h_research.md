# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/hv_vhca_stats.h

## Purpose
Provides the mlx5e Hyper-V VHCA stats feature interface and compile-time stubs when Hyper-V PCI support is unavailable.

## Important APIs/Data Structures
Declares `mlx5e_hv_vhca_stats_create(struct mlx5e_priv *priv)` and `mlx5e_hv_vhca_stats_destroy(struct mlx5e_priv *priv)` under `CONFIG_PCI_HYPERV_INTERFACE`. Otherwise it supplies empty static inline implementations.

## Control Flow
Callers can unconditionally invoke create/destroy during mlx5e device lifecycle. When the config is enabled, the real implementation allocates and registers an agent; when disabled, calls compile away.

## Dependencies
Includes `en.h` for `struct mlx5e_priv`. The real implementation depends on Hyper-V VHCA libraries, but this header intentionally hides that from callers.

## Integration Points
Used by mlx5e initialization/cleanup code outside this subset to attach optional Hyper-V stats exporting without scattering config checks.

## Risks
The stubs make missing Hyper-V support silent by design. Callers must not assume `priv->stats_agent.agent` is valid after create because allocation or agent registration can fail.

## Test/Build Signals
Build should succeed in both enabled and disabled Hyper-V configurations. Runtime validation requires a Hyper-V environment capable of issuing stats-agent control commands.
