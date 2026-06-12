# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_dma_buf.h

## Purpose
`amdgpu_dma_buf.h` declares the AMDGPU PRIME DMA-buf interface. It exposes export/import helpers, the XGMI accessibility predicate, and the AMDGPU DMA-buf operations table to the rest of the driver.

## Important APIs and Data Structures
- `amdgpu_gem_prime_export(struct drm_gem_object *gobj, int flags)` exports an AMDGPU GEM object as a DMA-buf.
- `amdgpu_gem_prime_import(struct drm_device *dev, struct dma_buf *dma_buf)` imports a DMA-buf as a GEM object for an AMDGPU DRM device.
- `amdgpu_dmabuf_is_xgmi_accessible(struct amdgpu_device *adev, struct amdgpu_bo *bo)` reports whether a BO can be accessed over XGMI by another AMDGPU device.
- `extern const struct dma_buf_ops amdgpu_dmabuf_ops` identifies AMDGPU-owned DMA-bufs and supplies callback behavior.

## Control Flow
- DRM PRIME setup wires the export/import declarations into the AMDGPU DRM driver.
- DMA-buf code uses `amdgpu_dmabuf_ops` both as an operations table and as an identity check to detect AMDGPU-created buffers.
- XGMI checks are called during attach/map decisions to determine whether peer VRAM access is permitted.

## Dependencies
- Includes `<drm/drm_gem.h>` for GEM object declarations.
- Requires visible declarations for `struct drm_device`, `struct dma_buf`, `struct amdgpu_device`, and `struct amdgpu_bo` from surrounding AMDGPU/DRM headers.
- The implementation depends on DRM PRIME, Linux DMA-buf, TTM, VM, and XGMI subsystems.

## Integration Points
- Imported by AMDGPU GEM/DRM setup and by code paths that need to distinguish AMDGPU DMA-bufs from foreign DMA-bufs.
- Shares placement decisions with display scanout and CPU access policy through implementation calls into display helpers.
- Coordinates with XGMI topology code for direct peer access between AMD GPUs.

## Risks
- `amdgpu_dmabuf_ops` is an identity-sensitive symbol; changing it affects self-import and AMDGPU-to-AMDGPU detection.
- Import/export callers must respect returned `ERR_PTR()` values and object reference ownership.
- XGMI accessibility is only a predicate; callers still need reservation, mapping, and placement checks.

## Test and Build Signals
- Build failures indicate missing DMA-buf or DRM GEM declarations or mismatches with `amdgpu_dma_buf.c`.
- Runtime tests should verify PRIME export/import, same-device self-import, foreign import, and XGMI-accessible VRAM sharing paths.
- Negative tests should cover unsupported BOs, failed attachment, and non-XGMI/non-P2P devices.
