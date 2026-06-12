# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.c

## Purpose
Implements the core virtual memory manager: page-table tree allocation/reference tracking, sparse mappings, PFN mappings, VMA allocation/free trees, mapping/unmapping, bootstrap, join/part hooks, and VMM reference lifetime.

## Important APIs/Data Structures
Important data structures are `struct nvkm_vmm_iter`, `struct nvkm_vmm_pt`, `struct nvkm_vma`, `struct nvkm_vmm_page`, and backend `struct nvkm_vmm_desc_func`. Public APIs include `nvkm_vmm_new_()`, `nvkm_vmm_new()`, `nvkm_vmm_get/put()`, `nvkm_vmm_map()`, `nvkm_vmm_unmap()`, raw/PFN helpers, `nvkm_vmm_boot()`, `nvkm_vmm_ref/unref()`, `nvkm_vmm_join()`, and `nvkm_vmm_part()`.

## Control Flow
The central iterator decomposes an address into page-table indices, walks depth-first, allocates software/hardware page tables on ref operations, writes PDE/PTEs through backend callbacks, tracks flush depth, and rolls back on allocation failure. VMA management keeps an address-ordered RB tree plus a size-ordered free tree and linked list, splitting/merging nodes on get/put/map/unmap/PFN operations. Mapping chooses a compatible page size, validates target/alignment/backend args, maps memory, tracks tags, and stores referenced memory. Destructor tears down mapped VMAs, bootstrap refs, null page, and page directory storage.

## Dependencies
Depends on `vmm.h`, `subdev/fb.h`, MMU page-table cache helpers, backend VMM descriptors, `nvkm_memory` operations, RB tree/list primitives, mutexes, and optional R535 VASPACE deletion.

## Integration Points
This is the hub used by BAR mappings, instmem BAR2 mappings, user VMM objects, memory objects, and hardware-specific VMM backend files. Backend generation files provide the descriptor callbacks that actually encode PTE/PDE data.

## Risks
The highest risks are reference-count imbalance in dual page-table paths, sparse/managed/raw interaction, failure rollback, and lock ordering across `vmm`, `ref`, and `map` mutexes. Address arithmetic overflow and page-size alignment checks guard many paths but are still critical.

## Test/Build Signals
Build signals are successful linkage to all backend descriptor callbacks and MMU PT cache helpers. Runtime signals include stable VMA split/merge behavior, no leaked mapped memory/tags, correct TLB/cache flushes after PTE changes, and successful bootstrap of page-table memory.
