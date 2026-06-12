# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_malloc.c

## Purpose
`sym_malloc.c` implements the private allocator used by the Symbios 53C8XX driver for naturally aligned DMA-visible memory. The allocator serves SCRIPTS data structures whose addresses must be power-of-two aligned and quickly translatable from kernel virtual addresses to bus addresses.

## Important APIs/Data Structures
- `___sym_malloc()` allocates the smallest power-of-two chunk that can hold a request from a per-pool free-list array.
- `___sym_mfree()` returns a chunk and coalesces it with its buddy when possible.
- `__sym_calloc2()` and `__sym_mfree()` add zeroing, debug logging, and warning behavior around the raw allocator.
- `mp0` is the default non-DMA pool used for allocator metadata such as DMA pool descriptors and VTOB nodes.
- `___get_dma_mem_cluster()` allocates a coherent DMA cluster and records its virtual-to-bus mapping in a hash table.
- `___cre_dma_pool()`, `___get_dma_pool()`, and `___del_dma_pool()` manage one DMA pool per DMA identity.
- Public APIs `__sym_calloc_dma()`, `__sym_mfree_dma()`, and `__vtobus()` are the functions used by the rest of the Symbios driver.
- `sym53c8xx_lock` serializes allocator metadata, pool lists, free lists, and virtual-to-bus hash tables.

## Control Flow
Allocation starts in `__sym_calloc_dma()`. It locks the global allocator, finds or creates the DMA pool for the supplied device/DMA identity, obtains a suitably sized aligned chunk, zeroes it, and possibly deletes the pool again if no cluster survived allocation failure. If the pool needs a new cluster, the DMA pool method allocates coherent memory and inserts a `sym_m_vtob` record in the pool hash table.

Freeing starts in `__sym_mfree_dma()`. It finds the matching pool, releases the chunk into the buddy-like allocator, coalesces free buddies, and under `SYM_MEM_FREE_UNUSED` returns whole unused clusters to the kernel and removes an empty DMA pool.

Virtual-to-bus translation in `__vtobus()` rounds the supplied virtual address down to the cluster base, looks up the matching `sym_m_vtob` entry, and adds the in-cluster offset to the coherent DMA address. Failure is treated as fatal with `panic()`.

## Dependencies
- `sym_glue.h` and `sym_hipd.h` provide pool types, cluster constants, DMA allocation helpers, debug macros, and `printf`/kernel wrappers.
- Linux coherent DMA allocation is reached through `sym_m_get_dma_mem_cluster()` and `sym_m_free_dma_mem_cluster()` from the header.
- The allocator assumes `SYM_MEM_CLUSTER_SIZE`, `SYM_MEM_SHIFT`, and `SYM_MEM_CLUSTER_MASK` match the SCRIPTS layout constraints.

## Integration Points
- Called by Symbios HCB, CCB, queue, target, and LUN allocation paths through the `sym_calloc_dma()` and `sym_mfree_dma()` macros.
- `vtobus()` is used when preparing SCRIPTS-visible bus addresses for allocated driver structures.
- Pool identity is `struct device *`, tying coherent memory and DMA mappings to the Linux device owning the HBA.

## Risks
- The allocator is intentionally simple and not general-purpose; all sizes must be at most one cluster and should fit the power-of-two alignment model.
- `__vtobus()` panics if asked to translate a pointer that was not allocated from the matching DMA pool.
- Pool deletion under `SYM_MEM_FREE_UNUSED` makes lifetime accounting important; an incorrect `nump` value can free metadata while chunks are still referenced.
- Pointer arithmetic on `void *` in `__vtobus()` relies on compiler behavior accepted by this kernel tree.
- This snapshot shows a duplicated `if (vaddr)` in `___get_dma_mem_cluster()`, which is harmless logically but is a source-quality/build-warning signal.

## Test/Build Signals
- Build depends on `SYM_MEM_FREE_UNUSED`, `SYM_MEM_CLUSTER_*`, and DMA abstraction definitions being consistent with `sym_hipd.h`.
- Unit-style validation should allocate and free sizes across every allocator bucket, verify buddy coalescing, and translate interior addresses inside clusters.
- Runtime validation should stress command allocation/free under interrupt and error-handler contexts because the public APIs use `GFP_ATOMIC` and a spinlock.
- DMA mapping validation should confirm that SCRIPTS bus addresses returned by `__vtobus()` match the coherent allocations observed by hardware.
