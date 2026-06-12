# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_prime.c

## Purpose
Implements vmwgfx PRIME handle/fd conversion glue. It supports exporting/importing handles through TTM and GEM paths while leaving dma-buf attachment and DMA mapping unsupported for external virtual devices.

## Important APIs/data structures
Exports `vmw_prime_dmabuf_ops`, `vmw_prime_fd_to_handle()`, and `vmw_prime_handle_to_fd()`. The dma-buf ops return `-ENOSYS` for attach/map support and provide empty detach/unmap callbacks.

## Control flow
`fd_to_handle` first attempts `ttm_prime_fd_to_handle()` and falls back to DRM GEM PRIME import. `handle_to_fd` routes high handles through TTM PRIME. Lower handles are looked up as vmwgfx BOs; dumb BOs use GEM PRIME directly, while non-dumb BOs prefer an associated surface handle when one exists, falling back to GEM PRIME.

## Dependencies
Depends on vmwgfx driver and BO helpers, TTM object handling, DRM GEM PRIME helpers, and Linux dma-buf definitions.

## Integration points
Used by DRM PRIME ioctl paths for vmwgfx. It bridges older vmwgfx TTM objects, GEM dumb buffers, and surface-associated buffers into fd export/import behavior.

## Risks
External dma-buf device attachment is explicitly unsupported, so inter-device sharing may fail after handle conversion. The lower-handle path depends on handle ranges and surface-handle lookup behavior remaining consistent with vmwgfx object allocation.

## Test/build signals
Build coverage comes from vmwgfx. Runtime signals include successful dumb-buffer PRIME export/import, TTM object fd conversion, and expected `-ENOSYS` from unsupported dma-buf map/attach operations.
