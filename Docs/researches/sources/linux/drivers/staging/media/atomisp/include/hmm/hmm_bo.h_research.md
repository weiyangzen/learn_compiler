# Research: sources/linux/drivers/staging/media/atomisp/include/hmm/hmm_bo.h

## Purpose
This header defines the buffer-object layer backing atomisp HMM allocations. It models ISP virtual address ranges, physical page ownership, MMU binding, vmap/mmap state, reference counting, and the device-wide free/allocated address-space indexes.

## Important APIs and Data Structures
`struct hmm_bo_device` owns an `isp_mmu`, virtual address range metadata, the full BO list, allocated/free rbtrees, a mutex for tree updates, and a slab cache. `struct hmm_buffer_object` stores its owning device, list/kref nodes, pages, mutex, type, mmap count, status flags, vmap address, address range, page count, and same-size free-list links. APIs include BO allocation/release/ref/unref, device init/exit/status checks, page allocation/free, bind/unbind, vmap/flush/vunmap, mmap, and searches by ISP or vmap address.

## Control Flow
The expected lifecycle is: initialize `hmm_bo_device` with an MMU driver and address range, allocate a BO for a page count, allocate physical pages or wrap vmalloc memory, bind pages into ISP virtual space, optionally vmap or mmap for CPU/userspace access, unmap/unbind/free pages as references drop, and exit the device at teardown. Status bits such as `HMM_BO_ALLOCED`, `HMM_BO_PAGE_ALLOCED`, `HMM_BO_BINDED`, `HMM_BO_MMAPED`, and `HMM_BO_VMAPED` track legal transitions.

## Dependencies
It depends on kernel list, rbtree, kref, spinlock, mutex, slab, page, and VMA infrastructure through included kernel headers, the atomisp ISP MMU interface in `isp_mmu.h`, common HMM guard macros, and `ia_css_types.h`.

## Integration Points
`hmm.h` exposes a higher-level API backed by the `hmm_bo_device` and BO operations declared here. The MMU binding functions integrate BO physical pages with ISP virtual addresses, while `hmm_bo_mmap()` exposes BO pages to userspace V4L2 mappings. Search helpers let HMM resolve an `ia_css_ptr` or vmapped pointer back to the owning BO.

## Risks
BO state is split across status bits, refcounts, list/rbtree membership, and page mappings, so missed transitions can leak memory or leave stale MMU mappings. Device-wide structures use both spinlocks and mutexes, which require careful lock ordering in the implementation. The ISP virtual address space is hard-coded as a 2 GB range starting at zero. Comments note special handling for free-tree nodes with equal page counts, which can corrupt allocation behavior if `prev`/`next` maintenance is wrong.

## Test and Build Signals
Build signals include clean compilation with the MMU and HMM common headers. Runtime validation should cover device init/exit, allocation and freeing across different page counts, vmalloc-backed BO creation, MMU bind/unbind, search by exact start and interior address, vmap cache flags, mmap size validation, and reference-drop cleanup without stale entries in the allocated or free rbtrees.
