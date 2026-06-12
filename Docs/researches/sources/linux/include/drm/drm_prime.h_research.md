# Research: sources/linux/include/drm/drm_prime.h

## Purpose
`drm_prime.h` declares DRM PRIME helpers for sharing GEM buffer objects through dma-buf file descriptors, including per-file import/export caches and scatter-gather conversion helpers.

## Important APIs/Data Structures
`struct drm_prime_file_private` stores a mutex plus rbtrees for dma-buf and handle caches. Export APIs include `drm_gem_dmabuf_export()`, `drm_gem_dmabuf_release()`, handle-to-dma-buf/fd conversion, map attach/detach, DMA map/unmap, vmap/vunmap, mmap, `drm_prime_pages_to_sg()`, and `drm_gem_prime_export()`. Import APIs include exported-buffer detection, import through a device, generic import, GEM destroy with SG table, and SG-to-page/DMA-address array conversion.

## Control Flow
Userspace or another driver converts between GEM handles, dma-bufs, and FDs. Export paths wrap a GEM object as a dma-buf and provide mapping, vmap, mmap, and release hooks. Import paths attach a dma-buf to a device, create or reuse a GEM object, and maintain per-file caches to avoid duplicate handles.

## Dependencies
The header depends on mutexes, rbtrees, scatterlists, dma-buf types, DMA direction, iosys maps, GEM objects, DRM devices, and DRM file-private state.

## Integration Points
PRIME is the main cross-driver buffer sharing layer for DRM GEM. It integrates with dma-buf attachment/map operations, user FD passing, GEM lifetime, and per-open-file handle management.

## Risks
The highest risks are lifetime and cache coherence: dma-buf references, GEM references, scatterlist ownership, and per-file cache locking must match. Incorrect SG conversion can truncate pages or DMA addresses. mmap/vmap paths must respect object memory placement.

## Test/Build Signals
Test signals include handle-to-fd and fd-to-handle round trips, duplicate import cache hits, dma-buf attach/map/unmap, vmap/vunmap, mmap, SG table conversion, and cleanup of imported/exported GEM objects.
