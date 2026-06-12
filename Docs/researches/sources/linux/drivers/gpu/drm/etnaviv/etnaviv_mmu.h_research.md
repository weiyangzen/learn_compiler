# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_mmu.h

## Purpose
`etnaviv_mmu.h` defines the shared MMU abstraction used by Etnaviv GPU, GEM, command-buffer, and IOMMU-version files. It separates generic address-space policy from MMUv1/MMUv2 page-table implementations.

## Important APIs/Data Structures
Important definitions include `ETNAVIV_PROT_READ`, `ETNAVIV_PROT_WRITE`, `enum etnaviv_iommu_version`, `struct etnaviv_iommu_ops`, `struct etnaviv_iommu_global`, and `struct etnaviv_iommu_context`. The global object stores the selected version, ops, bad page, memory base, shared MMUv1 context, or MMUv2 PTA state. Public prototypes cover global init/fini, context init/get/put/restore, GEM mapping, suballoc VA mapping, dumps, and version-specific allocators.

## Control Flow
The header has no standalone runtime flow. Its ops table defines the callback contract: `init`, `free`, `map`, `unmap`, `dump_size`, `dump`, and `restore`. Generic code calls these through `context->global->ops`.

## Dependencies
The header forward-declares GPU, GEM object, VRAM mapping, and command-buffer suballocator types. It relies on kernel krefs, mutexes, lists, bitmaps, DMA addresses, and `drm_mm`.

## Integration Points
`etnaviv_gpu.c` stores an active `mmu_context`; `etnaviv_mmu.c` implements the generic APIs; `etnaviv_iommu.c` and `etnaviv_iommu_v2.c` provide ops; submit/GEM code uses mapping APIs.

## Risks
The lifetime model is reference-counted and shared across subsystems; forgetting `etnaviv_iommu_context_put()` leaks page tables, while premature put can invalidate active GPU mappings. MMUv2 PTA constants also bound the number of concurrent contexts.

## Test/Build Signals
Compile signals come from all Etnaviv MMU users. API changes here require rebuilding submit, GPU, GEM, command-buffer, and both IOMMU implementation files.
