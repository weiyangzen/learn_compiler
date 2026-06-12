# Research: sources/linux/arch/sh/mm/kmap.c

## Purpose
- Implements coherent kmap support for SH highmem-style mappings, with explicit cache cleanliness and TLB maintenance.

## Important APIs/Data Structures
- Important routines are the coherent kmap/kunmap helpers centered on a cached `kmap_coherent_pte` slot.
- Locally defined functions include kmap_coherent_init, kmap_coherent, kunmap_coherent.

## Control Flow
- The code validates page cleanliness, disables page faults, installs the temporary mapping PTE, flushes a single TLB entry, returns the virtual address, and later tears the slot down.

## Dependencies
- Includes architecture and kernel interfaces: linux/mm.h, linux/init.h, linux/mutex.h, linux/fs.h, linux/highmem.h, linux/module.h, asm/mmu_context.h, asm/cacheflush.h.
- Depends on page flags, PTE helpers, local TLB flush routines, and generic kmap callers.

## Integration Points
- Supports temporary kernel mappings of pages that must remain cache-coherent on SH.

## Risks
- The code assumes strict invariants around `PG_dcache_clean` and slot emptiness; violating them can expose stale aliases or overwrite the reserved mapping.

## Test/Build Signals
- File size is 66 lines, which is a rough signal of maintenance complexity and review surface.
- Validation requires coherent map/unmap sequences under memory pressure and aliasing-sensitive workloads.
