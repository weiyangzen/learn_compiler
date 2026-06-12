# Research: sources/linux/mm/kasan/quarantine.c

## Purpose
`quarantine.c` implements Generic KASAN's freed-object quarantine. Quarantine delays returning freed slab objects to the allocator so use-after-free bugs remain detectable before the memory is reused.

## Important APIs and Data Structures
The basic queue type is `struct qlist_head`, a singly linked list with byte accounting and an offline flag. Per-CPU queues are stored in `cpu_quarantine`; global FIFO batches are stored in `global_quarantine[]` with `quarantine_head`, `quarantine_tail`, `quarantine_size`, and `quarantine_lock`. `remove_cache_srcu` coordinates cache removal with concurrent reduction. Public functions are `kasan_quarantine_put()`, `kasan_quarantine_reduce()`, and `kasan_quarantine_remove_cache()`.

## Control Flow
`kasan_quarantine_put()` obtains the object's `kasan_free_meta`, disables interrupts, appends the object to the local CPU queue, and moves oversized CPU batches into the global quarantine under lock. `kasan_quarantine_reduce()` checks the global size limit, recalculates limits from total RAM and online CPU count, removes the oldest global batch when needed, frees it outside the global lock, and uses SRCU so cache removal cannot miss objects in transient local lists. `kasan_quarantine_remove_cache()` drains matching objects from all CPU queues, shrink queues, and global batches, then waits for SRCU before returning.

## Dependencies
The file depends on Generic KASAN metadata from `kasan.h`, slab internals from `../slab.h`, per-CPU storage, raw spinlocks, SRCU, CPU hotplug, memory size accounting, and KASAN free metadata layout. It is selected only for `CONFIG_KASAN_GENERIC`.

## Integration Points
`common.c` calls `kasan_quarantine_put()` when freeing slab objects and `kasan_quarantine_reduce()` on blocking allocation paths. `generic.c` calls `kasan_quarantine_remove_cache()` during cache shrink and shutdown. CPU hotplug registration via `late_initcall(kasan_cpu_quarantine_init)` marks per-CPU queues online/offline and frees offline CPU queues.

## Risks
Concurrency is the primary risk. Interrupt disabling in `kasan_quarantine_put()`, `on_each_cpu()` in cache removal, and SRCU in reduction/removal are required to avoid missing objects or corrupting per-CPU queues. Incorrect byte accounting can cause excessive memory retention or weak UAF detection. Free metadata can live inside the freed object, so `init_on_free` handling must zero it only when appropriate.

## Test and Build Signals
The file builds under `CONFIG_KASAN_GENERIC` through the Makefile. Runtime signals include KASAN UAF detection before reuse, successful cache destruction after quarantined objects are removed, CPU hotplug queue cleanup, and KUnit tests covering kmalloc UAF, double-free, invalid-free, kmem_cache shutdown, and mempool behavior.
