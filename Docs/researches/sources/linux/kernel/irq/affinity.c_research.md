# Research: sources/linux/kernel/irq/affinity.c

## Purpose
Calculates default interrupt affinity masks for multiqueue devices and determines an appropriate number of IRQ vectors given pre/post reserved vectors and CPU topology.

## Important APIs/data structures
Public APIs are `irq_create_affinity_masks()` and `irq_calc_affinity_vectors()`. They operate on `struct irq_affinity`, `struct irq_affinity_desc`, `irq_default_affinity`, and CPU masks produced by `group_cpus_evenly()`.

## Control flow
`irq_create_affinity_masks()` computes the number of affinity-managed vectors after subtracting pre/post vectors, installs `default_calc_sets()` if no callback is provided, and calls `affd->calc_sets()`. It allocates one descriptor per vector, fills reserved pre-vectors with default affinity, spreads each set over present CPUs using `group_cpus_evenly()`, fills any remaining vectors with default affinity, and marks the non-reserved middle range as managed. `irq_calc_affinity_vectors()` returns reserved vectors plus either callback-driven maximum set size or CPU possible count, bounded by `maxvec`.

## Dependencies
Depends on SMP build inclusion, cpumask helpers, `group_cpus_evenly()`, and IRQ affinity structure definitions.

## Integration points
Used by driver and MSI allocation paths that request managed interrupt spreading. The generated descriptors are passed into IRQ descriptor allocation routines such as `__irq_alloc_descs()`.

## Risks
Bad `calc_sets()` callbacks can exceed `IRQ_AFFINITY_MAX_SETS` or request inconsistent set sizes. If pre/post reservations consume all vectors, no masks are returned but callbacks still run so drivers can adapt. Allocation failure returns NULL.

## Test/build signals
Built under `CONFIG_SMP`. Signals include expected mask distribution across CPUs, correct managed marking only for affinity vectors, and vector count calculations matching CPU count and device reservation constraints.
