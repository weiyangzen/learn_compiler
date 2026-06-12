# Research: sources/linux/drivers/vdpa/vdpa_user/iova_domain.c

## Purpose
This file implements the VDUSE MMU-backed software IOTLB and bounce-buffer domain. It maps device IOVAs to kernel/user pages, manages streaming and coherent IOVA allocation, supports mmap faults for user access, and synchronizes DMA data through bounce pages.

## Important APIs/Data Structures
Public APIs include `vduse_domain_create`, `vduse_domain_destroy`, `vduse_domain_set_map`, `vduse_domain_clear_map`, `vduse_domain_map_page`, `vduse_domain_unmap_page`, `vduse_domain_alloc_coherent`, `vduse_domain_free_coherent`, CPU/device sync helpers, bounce-map reset, user bounce-page add/remove, and init/exit. Local helpers manage `vdpa_map_file` references, `vhost_iotlb_map` entries, `vduse_bounce_map` records, anonymous inode mmap, and IOVA domains.

## Control Flow
Domain creation allocates IOTLB state, bounce maps, an anonymous file, locks, and two IOVA domains. Streaming map allocates an IOVA inside the bounce window, initializes the bounce IOTLB range if needed, records original physical addresses per bounce chunk, and optionally copies data for device access. Unmap optionally copies data back for CPU access, clears bounce mappings, and frees the IOVA. Coherent allocation maps the original kernel buffer directly in the IOTLB and frees it later. mmap faults resolve either bounce pages or coherent pages by IOVA. Release tears down IOTLB mappings, user/kernel bounce pages, IOVA domains, and allocated memory.

## Dependencies
The file depends on IOVA allocator APIs, vhost IOTLB, anonymous inode files, mmap fault handling, page mapping helpers, DMA direction/attribute semantics, and `iova_domain.h`.

## Integration Points
`vduse_dev.c` uses this domain to back VDUSE device DMA and expose memory mappings to user space. The IOTLB maps carry `vdpa_map_file` context so file references stay alive while mappings exist.

## Risks
Bounce-page correctness depends on lock discipline across `iotlb_lock` and `bounce_lock`. Partial user-bounce-page mapping is rejected. Copy direction must match DMA direction or data corruption can occur. The release path must drop file references for all IOTLB maps. Page-size larger than 4 KiB is explicitly handled by sharing head bounce pages across smaller bounce-map chunks.

## Test/Build Signals
Runtime validation includes successful domain creation, map/unmap cycles, coherent allocation/free, mmap faults returning valid pages, user bounce pages switching in/out, and no leaked file/page references. Build requires IOVA cache init/exit and vhost IOTLB symbols.
