# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_prime.c

## Purpose
`nouveau_prime.c` implements Nouveau's DRM PRIME/DMA-BUF import, export, pin, unpin, and sg-table helpers.

## Important APIs/Data Structures
The file provides `nouveau_gem_prime_get_sg_table()`, `nouveau_gem_prime_import_sg_table()`, `nouveau_gem_prime_pin()`, `nouveau_gem_prime_unpin()`, and `nouveau_gem_prime_export()`. It operates on `struct nouveau_bo`, `struct drm_gem_object`, `struct dma_buf_attachment`, `struct sg_table`, and shared `dma_resv`.

## Control Flow
Export rejects `no_share` BOs, asks TTM to prepare export with a non-evicting, interruptible operation context, then calls generic DRM GEM PRIME export. Import locks the dma-buf reservation object, allocates a GART-only Nouveau BO backed by the imported sg-table/reservation object, initializes GEM, and returns the GEM object. Pin/unpin force imported/exported buffers into GART through Nouveau BO pin helpers. SG-table export converts TTM pages to an sg-table.

## Dependencies
It depends on Linux DMA-BUF, DRM PRIME helpers, TTM TT pages, Nouveau GEM/BO helpers, and the GEM object function table.

## Integration Points
`nouveau_gem_object_funcs` references these callbacks for GEM PRIME operations. DMA-BUF sharing with other drivers enters Nouveau through this file.

## Risks
`no_share` objects must remain non-exportable because they are tied to a private GPUVM reservation object. Import error paths rely on reservation locking and GEM/BO initialization ordering. Pin failure is normalized to `-EINVAL`, losing detailed error information.

## Test/Build Signals
Runtime signals include successful dma-buf export/import between Nouveau and another DRM driver, rejection of `NO_SHARE` exports, and correct GART pinning/unpinning without reservation warnings.
