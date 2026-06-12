# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/mlx5_irq.h

## Purpose
This header declares the mlx5 IRQ table, IRQ pool, vector request/release, notifier, and affinity APIs used by EQ and completion-vector management.

## Important APIs/Data Structures
It forward-declares `struct mlx5_irq`, `struct cpu_rmap`, and `struct mlx5_irq_pool`, and defines `MLX5_COMP_EQS_PER_SF`. Table APIs include init/cleanup/create/destroy/free-irqs and accessors for completion pool, number of completion vectors, SF vectors, and the table object. Vector APIs request/release control and completion IRQs, attach/detach notifier blocks, and query affinity mask, index, and Linux IRQ number. SF affinity APIs are real under `CONFIG_MLX5_SF` and stubs otherwise.

## Control Flow
Core setup initializes the table before load, creates IRQs during load, and destroys/free them during unload or fast shutdown. Consumers request vectors, attach notifiers for interrupt handling, and release them when EQs or channels are destroyed. SF builds can request affinity-managed IRQs automatically or from a pool.

## Dependencies
The header depends on mlx5 driver types, Linux IRQ affinity descriptors, notifier blocks, cpumasks, cpu rmap, and the `CONFIG_MLX5_SF` symbol.

## Integration Points
`main.c` initializes and creates/destroys IRQ tables around EQ setup. EQ, channel, SF, and networking code use vector request APIs to bind interrupt handlers to mlx5 IRQ objects.

## Risks
IRQ lifetime must match EQ/channel lifetime; releasing a vector with attached notifiers or using a vector after table destroy can crash. Stub SF affinity functions return `-EOPNOTSUPP`, so callers must handle unsupported builds.

## Test/Build Signals
Build with and without `CONFIG_MLX5_SF`. Runtime validation should cover IRQ table create/destroy, vector request/release, notifier attach/detach, affinity mask queries, SF auto-affinity allocation, and cleanup after fast unload.
