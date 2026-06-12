# Research: sources/linux/drivers/staging/media/atomisp/pci/hmm/hmm_bo.c

## Purpose
This file implements the HMM buffer-object allocator behind AtomISP CSS memory management. It tracks the ISP virtual address space, splits and merges free ranges, allocates page backing, binds pages into the ISP MMU, supports vmap and userspace mmap, and releases objects through krefs.

## Important APIs/Data Structures
Key APIs are `__bo_init`, `__bo_insert_to_free_rbtree`, `__bo_insert_to_alloc_rbtree`, `__bo_take_off_handling`, `hmm_bo_device_init`, `hmm_bo_release`, `hmm_bo_device_exit`, `hmm_bo_device_inited`, `hmm_bo_allocated`, `free_pages_bulk_array`, `free_private_bo_pages`, `alloc_private_pages`, `alloc_vmalloc_pages`, `hmm_bo_alloc_pages`, `hmm_bo_free_pages`, `hmm_bo_page_allocated`, `hmm_bo_bind`, `hmm_bo_unbind`, `hmm_bo_binded`, `hmm_bo_flush_vmap`, `hmm_bo_vunmap`, `hmm_bo_ref`, `kref_hmm_bo_release`, `hmm_bo_unref`, `hmm_bo_vm_open`, `hmm_bo_vm_close`, `hmm_bo_mmap`. The central structures are `struct hmm_bo_device` and `struct hmm_buffer_object`, which carry rb-tree nodes, list links, virtual start/end ranges, page arrays, status flags, krefs, vmap state, and mmap counters.

## Control Flow
Initialization creates the ISP MMU context, one BO covering the full virtual range, a slab cache, a full-range free rb-tree, and the full BO list. Allocation searches the free rb-tree for a suitable range, splits larger ranges, and inserts the result into the allocated rb-tree. Release removes an allocated BO, unbinds or frees leaked resources if needed, merges adjacent free ranges, and reinserts the merged range. Page allocation either bulk-allocates private pages and marks them uncacheable or maps pages from a vmalloc buffer. Bind/unbind loops over pages and maps/unmaps each page in the ISP MMU. Vmap, mmap, and kref callbacks maintain host mappings and lifetime.

## Dependencies
The file depends on Linux rb-trees, lists, slab caches, page allocation, vmalloc/page translation, cacheability controls, remap-pfn-range, krefs, VMA operations, AtomISP logging, and the ISP MMU abstraction.

## Integration Points
`hmm.c` calls this layer for every allocation, free, load/store validation, vmap, and mmap operation. The ISP MMU receives physical page mappings from this file, and userspace mapping paths receive VMA callbacks that keep BO references alive.

## Risks
Allocator correctness depends on free-tree and full-list synchronization during split, removal, and merge. Status flags must accurately reflect page allocation, MMU binding, vmap, and mmap state or release can leak mappings or free live pages. Private pages are made uncacheable and later restored to write-back; failure paths must keep that balanced. The mmap path requires VMA size to exactly match BO size.

## Test/Build Signals
Build requires HMM BO headers, AtomISP internals, MMU support, and memory-management kernel APIs. Tests should exercise exact-fit and split allocations, adjacent merge on release, out-of-memory paths, private and vmalloc page backing, MMU map failure unwind, cached/uncached vmap switching, mmap open/close refcounts, and cleanup with live allocated BOs.
