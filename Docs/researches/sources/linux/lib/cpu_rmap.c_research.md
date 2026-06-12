# Research: sources/linux/lib/cpu_rmap.c

## Purpose
Implements CPU affinity reverse maps, a helper structure that maps each possible CPU to the nearest object with known affinity. It also provides IRQ-specific glue so interrupt affinity changes automatically refresh the reverse map.

## Important APIs/Data Structures
`alloc_cpu_rmap()`, `cpu_rmap_add()`, `cpu_rmap_update()`, `cpu_rmap_put()`, `free_irq_cpu_rmap()`, `irq_cpu_rmap_add()`, and `irq_cpu_rmap_remove()` are the external entry points. The important state is `struct cpu_rmap`, especially its `near[]` per-CPU nearest-object records, object pointer array, size, and `kref`; `struct irq_glue` embeds `struct irq_affinity_notify` plus the rmap and object index.

## Control Flow
Allocation sizes the flexible object array after `near[nr_cpu_ids]`, initializes every possible CPU to a round-robin object at infinite distance, and returns a refcounted map. Updates invalidate CPUs that previously pointed at the changed object, assign distance zero to CPUs in the new affinity mask, expand the update mask to affected NUMA nodes, and copy nearest objects from sibling, core, then node masks. IRQ registration allocates glue, adds it as an rmap object, registers an affinity notifier, and later release clears the object slot and drops the rmap reference.

## Dependencies
Depends on `linux/cpu_rmap.h`, IRQ affinity notifiers, krefs, CPU topology masks, NUMA node masks, online/possible CPU iteration, cpumask allocation, and exported-symbol infrastructure.

## Integration Points
Network and storage drivers can use this to steer per-CPU work to nearby queue or IRQ objects. The IRQ path integrates directly with `irq_set_affinity_notifier()`, so interrupt affinity updates are reflected without driver-local polling.

## Risks
The allocator assumes `size` is nonzero and no larger than the u16 index space. Update coverage is limited to sibling, core, and node distances; remote NUMA distance ordering is not modeled. IRQ glue lifetime is shared between the notifier subsystem and rmap reference count, so error paths must clear object slots and put references exactly once.

## Test/Build Signals
Build signals are exported symbols resolving for driver users. Runtime signals include successful rmap allocation, correct nearest-object changes after affinity updates, notifier release clearing object slots, and no warnings from failed `cpu_rmap_update()` allocations.
