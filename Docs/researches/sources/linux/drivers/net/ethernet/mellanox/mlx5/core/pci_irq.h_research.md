# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/pci_irq.h

## Purpose
This private header exposes the IRQ pool shape and low-level IRQ reference helpers shared by mlx5 PCI IRQ management and related affinity/EQ code.

## Important APIs/Data Structures
`struct mlx5_irq_pool` defines the IRQ pool name, xarray allocation range, mutex, IRQ xarray, sharing thresholds, per-CPU accounting, and owning `mlx5_core_dev`. Constants describe mlx5 IRQ name sizes and `MLX5_EQ_REFS_PER_IRQ`, the conversion factor between EQ references and IRQ sharing thresholds. The header declares `mlx5_irq_alloc()`, `mlx5_irq_get_locked()`, `mlx5_irq_read_locked()`, `mlx5_irq_put()`, and `mlx5_irq_get_pool()`. `mlx5_irq_pool_is_sf_pool()` classifies pools whose names begin with `mlx5_sf`.

## Control Flow
The header itself has no executable control flow beyond the inline SF-pool check. Its declared functions are used by IRQ pool request/release code to allocate vectors, inspect or increment references under the pool lock, and drop references when EQs detach.

## Dependencies
It depends on mlx5 core driver definitions, Linux xarray limits, mutexes, and the opaque `struct mlx5_irq`/`struct cpu_rmap` types supplied by the implementation or optional RFS code.

## Integration Points
`pci_irq.c` provides the implementation. Affinity code and EQ code use the pool fields and refcount helpers to decide when IRQs can be shared, reused, or released.

## Risks
Because `struct mlx5_irq_pool` is exposed, callers can accidentally rely on implementation details such as the xarray range or `irqs_per_cpu` layout. The inline SF-pool check is string-prefix based, so pool names must keep the expected `mlx5_sf` prefix.

## Test/Build Signals
Compilation validates include ordering and type visibility. Runtime signals come indirectly from IRQ allocation, sharing, and SF-pool behavior in `pci_irq.c` and users that include this header.
