# Research: sources/linux/drivers/gpu/drm/armada/armada_gem.c

## Purpose
Implements Armada GEM object allocation, backing, CPU mapping, mmap fault handling, dumb buffer creation, private GEM ioctls, PRIME export/import, DMA-buf mapping, and object destruction.

## Important APIs/Data Structures
- `struct armada_gem_object` tracks GEM object, CPU address, physical/device address, backing type, imported scatterlist, and optional update callback.
- `armada_gem_linear_back()` backs private objects either with small page allocations or the device linear memory `drm_mm`.
- `armada_gem_alloc_private_object()` and `armada_gem_alloc_object()` create private linear-style and shmem-style GEM objects.
- Private ioctls: `armada_gem_create_ioctl()`, `armada_gem_mmap_ioctl()`, and `armada_gem_pwrite_ioctl()`.
- PRIME hooks: `armada_gem_prime_export()`, `armada_gem_prime_import()`, and `armada_gem_map_import()`.

## Control Flow
Object allocation rounds sizes to page boundaries and initializes either private or shmem GEM backing. Dumb buffers compute aligned pitch, allocate a private object, linearly back it, create a handle, and drop the allocation reference. Linear backing uses small system pages for tiny CPU-only objects, otherwise reserves from `priv->linear`, clears it through write-combined mapping, and records physical/device addresses. Mmap faults insert PFNs from the object physical address. Pwrite validates userspace memory and object bounds, copies into a kernel-mapped object, and invokes an update callback used by cursor reloads. PRIME export builds a DMA-buf with custom map/unmap ops; import attaches without mapping until scanout needs `armada_gem_map_import()`.

## Dependencies
- Linux DMA-buf, DMA mapping, mmap, shmem, pages, and scatterlist APIs.
- DRM PRIME, GEM, and Armada UAPI ioctl definitions.
- Armada private linear allocator and GEM header contracts.

## Integration Points
- `armada_drv.c` wires GEM ioctls, fops, dumb create, and PRIME import.
- `armada_fb.c` requires mapped GEM objects for scanout and maps imported buffers.
- `armada_crtc.c` uses kernel-mapped GEM objects for hardware cursor images and update callbacks.
- Debugfs prints the linear allocator used here.

## Risks
- `armada_gem_pwrite_ioctl()` returns `-EINVAL` for unmapped objects without dropping its GEM reference on that path, which is a notable lifetime risk in this file.
- Imported DMA-bufs with more than one scatterlist entry are rejected; scanout cannot handle scattered imported buffers.
- Linear allocations use physical addresses and custom PFN mmap behavior rather than generic DMA helpers; architecture assumptions matter.
- Error paths in PRIME mapping must release shmem pages and sg tables exactly once.

## Test/Build Signals
- Build requires DMA-buf namespace import and DRM PRIME helpers.
- Runtime signals include dumb-buffer allocation, private GEM create/mmap/pwrite ioctl behavior, cursor pwrite-triggered update, successful single-entry PRIME import scanout, and clean debugfs linear allocator state after object release.
