# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_uvmm.h

## Purpose
Defines the public Nouveau UVMM types and entry points used by the DRM ioctl layer and BO migration paths.

## Important APIs/data structures
`struct nouveau_uvmm` embeds `drm_gpuvm`, a `nouveau_vmm`, a mutex, and a maple tree for sparse regions. `struct nouveau_uvma_region` tracks sparse VA ranges with a `kref`, dirty flag, and completion. `struct nouveau_uvma` wraps `drm_gpuva` with page shift, kind, and optional sparse-region ownership. `struct nouveau_uvmm_bind_job` extends `nouveau_job` with op lists and completion.

## Control flow
The header exposes init/bind ioctls, finalization, BO map-all/unmap-all helpers, and inline `nouveau_uvmm_lock()`/`unlock()` wrappers used to serialize GPUVA-space changes.

## Dependencies
Includes DRM GPUVM and Nouveau driver state. It forward-links to `nouveau_job`, sync arrays, GEM objects, and NVIF VMM through included driver headers.

## Integration points
Consumed by `nouveau_uvmm.c`, Nouveau ioctl dispatch, and BO move/validation code that invalidates or restores all GPUVM mappings for a BO.

## Risks
The structures encode locking assumptions: UVMM mutex protects VA-space mutations while GEM `dma_resv` protects per-BO GPUVA links. Misusing the inline locks or modifying embedded fields without these locks risks list corruption or stale invalidation flags.

## Test/build signals
Header build depends on DRM GPUVM availability. Compile failures usually indicate drift in `drm_gpuvm`, `nouveau_job`, or Nouveau sync structure definitions.
