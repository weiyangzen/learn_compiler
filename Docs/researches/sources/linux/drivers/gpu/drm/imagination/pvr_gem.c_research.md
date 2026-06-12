# Research: sources/linux/drivers/gpu/drm/imagination/pvr_gem.c

## Purpose
`pvr_gem.c` implements PowerVR GEM buffer allocation, validation, handle conversion, CPU mapping, cache synchronization, zeroing, DMA address lookup, mmap permission checks, and dma-buf export restrictions.

## Important APIs/data structures
Important public APIs are `pvr_gem_create_object()`, `pvr_gem_object_create()`, `pvr_gem_object_into_handle()`, `pvr_gem_object_from_handle()`, `pvr_gem_object_vmap()`, `pvr_gem_object_vunmap()`, and `pvr_gem_get_dma_addr()`. The file defines GEM object funcs for free, export, pin/unpin, sg-table retrieval, vmap/vunmap, and mmap.

## Control flow
Object creation validates size and flags, sets CPU-cached mode automatically for coherent DMA devices, creates a shmem GEM object, obtains backing pages/scatterlist, syncs for device access, and zeroes the object through a CPU mapping. CPU vmap/vunmap lock the reservation object and perform DMA syncs for CPU-cached mappings. Handle creation transfers a GEM reference to the DRM handle. Export and mmap reject PM/FW-protected or non-userspace-accessible objects respectively. DMA lookup walks the object's DMA scatterlist to find the bus address for a byte offset.

## Dependencies
The file depends on DRM GEM shmem and PRIME helpers, DMA mapping APIs, dma-resv locking, Linux device DMA attributes, scatterlist traversal, and PowerVR flags from `pvr_gem.h` and UAPI definitions.

## Integration points
All firmware objects, free-list backing pages, HWRT firmware structures, contexts, sync objects, and userspace BOs use this allocation layer. Firmware boot and free-list code rely on `pvr_gem_get_dma_addr()` and scatterlists to provide physical addresses to firmware/hardware.

## Risks
Flag validation is central to isolation: PM/FW-protected buffers must not become userspace CPU mappings or dma-buf exports. Cache synchronization depends on `sgt` presence and correct `PVR_BO_CPU_CACHED` handling. `pvr_gem_object_zero()` runs after object setup and maps the whole rounded allocation, so size validation must reject zero-length objects. DMA lookup assumes the scatterlist covers the full object.

## Test/build signals
Build signals include DRM shmem API compatibility and object-function shape. Runtime signals include successful BO creation and zeroing, mmap denial for protected buffers, export denial for PM/FW-protected objects, valid DMA addresses for firmware/free-list use, and no dma-resv lock warnings around vmap/vunmap.
