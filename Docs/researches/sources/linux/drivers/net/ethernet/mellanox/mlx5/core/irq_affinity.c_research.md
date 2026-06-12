# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/irq_affinity.c

## Purpose
`irq_affinity.c` allocates and shares mlx5 IRQs according to requested CPU affinity masks, balancing new IRQs across CPUs and reusing least-loaded compatible IRQs when possible.

## Important APIs/Data Structures
Public functions are `mlx5_irq_affinity_request()` and `mlx5_irq_affinity_irq_release()`. Internal helpers track per-CPU IRQ counts (`cpu_get()`, `cpu_put()`), choose the least-loaded online CPU from a requested mask, allocate a new IRQ from an xarray-backed pool, and find the least-loaded compatible existing IRQ.

The code operates on `struct mlx5_irq_pool`, `struct mlx5_irq`, `struct irq_affinity_desc`, xarray IRQ storage, pool thresholds, and optional `irqs_per_cpu` accounting.

## Control Flow
Request locks the pool, searches for a compatible IRQ whose affinity mask is a subset of the request mask, and reuses it if below `min_threshold`. Otherwise it tries to allocate a new IRQ. If allocation fails but a compatible IRQ exists, it shares the least-loaded IRQ. After unlocking, SF pools get a sysfs IRQ entry; if sysfs creation fails, the IRQ reference is dropped and an error is returned.

Release synchronizes the IRQ vector, removes SF sysfs state when needed, drops the IRQ reference, and decrements the per-CPU load counter only when the IRQ object is actually freed.

## Dependencies
The file depends on mlx5 core, IRQ pool helpers from `mlx5_irq.h`, PCI IRQ vector helpers, xarray allocation, cpumask APIs, auxiliary device sysfs hooks for SF pools, and IRQ synchronization.

## Integration Points
Completion/control EQ creation uses this allocator to obtain IRQs with suitable affinity. SF auxiliary devices expose IRQ information through sysfs when allocated from SF pools.

## Risks
The per-CPU counter is updated before `mlx5_irq_alloc()`; if allocation fails, this path does not visibly undo the counter in this file. Compatibility relies on `cpumask_subset(iter_mask, req_mask)`, which suits documented SF pool behavior but must match all pool types. Request and release must balance references so CPU counters and xarray entries remain accurate.

## Test/Build Signals
Runtime signals include "NO online CPUs in req_mask", "Didn't find a matching IRQ", overloaded IRQ debug logs, and sysfs IRQ entry creation failures. Build requires mlx5 IRQ pool APIs and auxiliary-device helpers.
