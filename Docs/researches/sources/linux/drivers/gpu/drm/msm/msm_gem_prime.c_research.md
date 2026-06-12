# Research: sources/linux/drivers/gpu/drm/msm/msm_gem_prime.c

## Purpose
Implements PRIME/dma-buf sharing operations for msm GEM objects, including sg_table export, vmap/vunmap, self-import fast path, external import, export, and PRIME pin/unpin.

## Important APIs and Data Structures
Public functions are `msm_gem_prime_get_sg_table()`, `msm_gem_prime_vmap()`, `msm_gem_prime_vunmap()`, `msm_gem_prime_import()`, `msm_gem_prime_import_sg_table()`, `msm_gem_prime_export()`, `msm_gem_prime_pin()`, and `msm_gem_prime_unpin()`. Local `msm_gem_prime_dmabuf_ops` supplies dma-buf attach/detach/map/unmap/release/mmap/vmap callbacks, with a custom release that drops msm VMA references.

## Control Flow
Export rejects `MSM_BO_NO_SHARE`, increments the BO's VMA reference, fills `dma_buf_export_info` with msm dma-buf ops and the object's reservation object, and calls DRM GEM dma-buf export. Release drops the VMA reference before DRM's dma-buf release. Import detects dma-bufs exported by the same msm device and returns an extra GEM object reference instead of reimporting; otherwise it uses DRM PRIME import. Import from sg_table delegates to `msm_gem_import()`. PRIME pin pins native pages unless the object is imported; unpin reverses it. Vmap/vunmap use locked msm GEM vaddr helpers.

## Dependencies
Depends on dma-buf, DRM PRIME helpers, `msm_gem.c` allocation/import/vmap/page-pin helpers, and `struct msm_gem_object` flags.

## Integration Points
Hooked into `struct drm_gem_object_funcs` in `msm_gem.c` and into DRM driver PRIME import callbacks in `msm_drv.c`. It bridges msm BOs to external dma-buf consumers/producers and keeps KMS VMA lifetime aligned with exported handles.

## Risks
`MSM_BO_NO_SHARE` must remain blocked for sg_table export, dma-buf export, and PRIME pin. `msm_gem_prime_get_sg_table()` assumes pages were already pinned. Self-import must only bypass reimport for dma-bufs exported by this exact msm device. Export increments `vma_ref`; the custom release must always run to avoid leaked KMS VMAs. Imported objects are treated as already pinned for PRIME pin/unpin.

## Test and Build Signals
Runtime validation should cover dma-buf export/import to self and other devices, mmap/vmap through dma-buf, PRIME pin/unpin balance, rejection of `MSM_BO_NO_SHARE`, imported sg_table lifetime, and release-time VMA reference cleanup.
