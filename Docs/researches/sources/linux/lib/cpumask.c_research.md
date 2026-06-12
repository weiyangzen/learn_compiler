# Research: sources/linux/lib/cpumask.c

## Purpose
Provides non-inline cpumask helpers that cannot live cleanly in headers: off-stack cpumask allocation/freeing, boot-time cpumask allocation, NUMA-aware CPU spreading, and per-CPU distributed arbitrary CPU selection.

## Important APIs/Data Structures
`alloc_cpumask_var_node()`, `alloc_bootmem_cpumask_var()`, `free_cpumask_var()`, and `free_bootmem_cpumask_var()` exist when `CONFIG_CPUMASK_OFFSTACK` is enabled. `cpumask_local_spread()`, `cpumask_any_and_distribute()`, and `cpumask_any_distribute()` are always provided and exported where appropriate. The key state is the per-CPU `distribute_cpu_mask_prev` cursor.

## Control Flow
Off-stack allocation uses `kmalloc_node(cpumask_size())` or `memblock_alloc_or_panic()` during init, with free paths returning memory to `kfree()` or memblock. `cpumask_local_spread()` wraps the caller index by online CPU count and asks scheduler NUMA code for the nth CPU near a node. Distributed selectors read the local CPU cursor, choose the next wrapped CPU in a mask or mask intersection, and update the cursor only on success.

## Dependencies
Depends on slab, memblock, cpumask internals, NUMA helpers, scheduler NUMA traversal, per-CPU variables, and optional debug map diagnostics.

## Integration Points
Used by kernel subsystems that need dynamically sized CPU masks under large `NR_CPUS`, NUMA-aware spreading of work, or simple repeated CPU selection that avoids always choosing the first set bit.

## Risks
The off-stack allocation API is conditional; callers must use header abstractions for non-offstack builds. Distributed selection intentionally skips CPU 0 on the first call due to initial cursor semantics. `cpumask_local_spread()` warns if scheduler NUMA lookup returns an invalid CPU, so bad online-mask state is visible.

## Test/Build Signals
Build signals include `CONFIG_CPUMASK_OFFSTACK` and `CONFIG_DEBUG_PER_CPU_MAPS` combinations. Runtime signals include non-NULL allocated masks, correct memblock boot allocation, valid online CPUs from local spreading, and stable round-robin distribution across repeated calls.
