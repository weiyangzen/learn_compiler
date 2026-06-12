# Research: sources/linux/include/linux/cpu_rmap.h

## Purpose
This header declares CPU affinity reverse-map support, a helper for finding the object nearest to a CPU based on affinity masks. It is commonly used to map CPUs to IRQ-affine resources.

## Important APIs/data structures
`struct cpu_rmap` stores a `kref`, object count, object pointer array, and per-CPU nearest index/distance entries. APIs include allocation, get/put, object addition, affinity update, lookup by CPU, and IRQ-specific helpers such as `alloc_irq_cpu_rmap()`, `irq_cpu_rmap_add()`, and `irq_cpu_rmap_remove()`.

## Control flow
Users allocate a map, add objects, update each object's affinity, and then perform CPU lookups through the precomputed `near[]` table. Reference counting controls lifetime, and IRQ helpers adapt the generic map to interrupt identifiers.

## Dependencies
It depends on cpumask types, GFP allocation flags, slab allocation, and kref. It uses flexible array storage for per-CPU nearest entries.

## Integration points
The file integrates network/storage drivers and interrupt affinity code that need fast CPU-to-queue or CPU-to-IRQ-object selection.

## Risks
The `near[]` table is indexed by CPU, so allocation must match the active CPU mask expectations. Lookups assume `cpu_rmap_update()` has populated valid nearest entries. Object lifetime must outlive references stored in `obj[]`.

## Test/build signals
Build coverage comes from drivers using IRQ CPU reverse maps. Runtime signals include balanced queue/IRQ selection, correct behavior after affinity changes, and clean kref release paths.
