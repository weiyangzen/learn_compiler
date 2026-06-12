# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_gem.c

## Purpose
Implements OMAP DRM GEM buffer objects, including object creation, mmap/fault handling, DMA/cache synchronization, TILER/DMM pinning, PRIME export hooks, fbdev rolling, debug output, and driver initialization for user-GART mappings.

## Important APIs/data structures
- `struct omap_gem_object` embeds `struct drm_gem_object` and tracks flags, tiled dimensions, roll offset, lock, DMA address, pin count, imported `sg_table`, TILER block, backing pages, DMA page addresses, and optional kernel vmap.
- Internal memory flags distinguish DMA API allocation, shmem backing, and imported dma-buf backing.
- `struct omap_drm_usergart` and `struct omap_drm_usergart_entry` reserve small TILER regions used to fault page-aligned CPU mappings for 2D tiled buffers.
- Public functions include `omap_gem_new()`, `omap_gem_new_handle()`, `omap_gem_new_dmabuf()`, `omap_gem_pin()`, `omap_gem_unpin()`, `omap_gem_get_sg()`, `omap_gem_mmap_offset()`, `omap_gem_mmap_size()`, `omap_gem_flags()`, and TILER helpers such as `omap_gem_rotated_dma_addr()` and `omap_gem_tiled_stride()`.

## Control flow
- Creation validates cache/tile flags, chooses shmem, DMA API, or dma-buf backing, aligns tiled dimensions through TILER helpers, initializes GEM/private GEM state, allocates contiguous WC memory when needed, and links the object on `priv->obj_list`.
- mmap offset setup calculates the exposed virtual size, especially for tiled buffers whose virtual stride differs from the actual backing size.
- Fault handling locks the object, attaches shmem pages if needed, then dispatches to 1D faults that insert backing PFNs or 2D faults that rotate through user-GART entries, pin a window into TILER, and insert sparse PFNs.
- Pinning returns a stable DMA address. Contiguous DMA/dma-buf objects are already addressable; non-contiguous scanout objects attach pages and, when DMM exists, reserve/pin a TILER block.
- Unpinning decrements the reference count and releases scatterlists or TILER mappings when the count reaches zero.
- DMA sync maps dirty cached pages for device access and evicts CPU mappings; CPU sync unmaps individual cached pages before faulting them back to userspace.
- Destruction evicts user-GART mappings, removes list membership, checks pins, releases pages/imports/vmaps/DMA allocations, and releases the GEM core object.

## Dependencies
Uses DRM GEM, PRIME, VMA manager, dumb-buffer helpers, shmem helpers, Linux DMA mapping, vmalloc, and OMAP-specific `omap_drv.h` plus `omap_dmm_tiler.h`. It calls TILER functions such as `tiler_reserve_1d()`, `tiler_reserve_2d()`, `tiler_pin()`, `tiler_unpin()`, `tiler_release()`, `tiler_ssptr()`, and format/stride helpers.

## Integration points
The dumb-buffer IOCTL path calls `omap_gem_dumb_create()` and `omap_gem_dumb_map_offset()`. Framebuffer and plane paths pin GEM-backed framebuffers and request DMA addresses or SG tables. PRIME export/import is connected through `omap_gem_object_funcs.export` and `omap_gem_new_dmabuf()`. PM resume repins live TILER blocks. DebugFS consumers can list object state through the describe functions.

## Risks
Locking and pin-count balance are critical because pages, SG tables, and TILER blocks share mutable state under `omap_obj->lock`. Cached shmem synchronization relies on page fault based invalidation and `dma_addrs` bookkeeping; missed syncs can corrupt scanout or CPU views. The 2D fault path uses a fixed stack array sized for 64 pages and assumes TILER user-GART geometry. `omap_gem_put_pages()` is a stub, so callers must not assume dynamic page release. `omap_gem_init()` can leak earlier reserved user-GART blocks if a later reservation fails before `priv->usergart` is assigned.

## Test/build signals
Build coverage depends on `CONFIG_DRM_OMAP`, optional `CONFIG_PM`, `CONFIG_DEBUG_FS`, and `CONFIG_DRM_FBDEV_EMULATION`. Runtime signals include successful dumb buffer creation/mmap, page faults for tiled and non-tiled objects, PRIME export/import, scanout pin/unpin cycles, suspend/resume repinning, and absence of FIFO/display corruption under cached shmem and DMM configurations.
