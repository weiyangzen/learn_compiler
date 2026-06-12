# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.h

## Purpose
Declares the Hyper-V VHCA agent framework interface and control-block wire structure for mlx5.

## Important APIs/Data Structures
`enum mlx5_hv_vhca_agent_type` defines control agent type 0, stats agent type 1, and a maximum of 32 agents. `struct mlx5_hv_vhca_control_block` contains capabilities, control bits, command/ack, version, rings, and reserved space. The header declares VHCA create/destroy/init/cleanup, invalidation callback, agent create/destroy, agent write, and private-data lookup.

## Control Flow
With `CONFIG_PCI_HYPERV_INTERFACE`, real declarations and the control block are available. Without it, VHCA create returns NULL, init returns success, cleanup/destroy/invalidate are no-ops, agent create returns NULL, and agent destroy is a no-op.

## Dependencies
Includes `en.h` and `lib/hv.h`, so it depends on mlx5 Ethernet/core context and Hyper-V config helpers. The fallback signatures preserve call-site compatibility in non-Hyper-V builds.

## Integration Points
Used by mlx5 Hyper-V support and feature agents that publish data or accept control commands through VHCA config blocks.

## Risks
Fallback stubs can make Hyper-V integrations appear initialized while no host communication exists. The agent type enum is used for bit masks and block offsets; changing values is ABI-sensitive. The control block layout must match host expectations.

## Test/Build Signals
Compile with and without Hyper-V PCI support. Runtime validation should verify control block size equals the config block size expected by `hv.c` users and that agent masks map correctly to control/capability bits.
