# Research: sources/linux/drivers/gpu/drm/tegra/fbdev.c

## Purpose
`fbdev.c` provides the fbdev emulation probe path for Tegra DRM. It allocates a scanout-capable GEM buffer, wraps it in a DRM framebuffer, maps it for CPU access when necessary, and fills `fb_info` for the Linux framebuffer console compatibility layer.

## Important APIs/data structures
The main entry point is `tegra_fbdev_driver_fbdev_probe()`. It also defines `tegra_fb_mmap()`, `tegra_fbdev_fb_destroy()`, `tegra_fb_ops`, and an empty `drm_fb_helper_funcs` instance. It uses `struct drm_fb_helper`, `struct drm_fb_helper_surface_size`, `struct tegra_bo`, and the Tegra framebuffer/GEM helpers `tegra_bo_create()`, `tegra_fb_alloc()`, and `__tegra_gem_mmap()`.

## Control flow
The probe computes bytes per pixel, aligned pitch using `tegra->pitch_align`, legacy pixel format, and backing size. It creates one Tegra BO and a single-plane DRM framebuffer, attaches the fb helper state, fills fbdev metadata, and maps the BO pages with write-combine attributes when the object is page-backed. The destroy path finalizes the helper, undoes the special vmap, removes the framebuffer, and releases the DRM client.

## Dependencies
This file depends on Linux fbdev interfaces, DRM fb helper APIs, Tegra GEM mmap behavior, and vmap/vunmap for page-backed allocations. It relies on `tegra_bo_create()` returning either a directly CPU-mapped DMA allocation or a page-backed IOMMU allocation.

## Integration points
It bridges DRM KMS framebuffers to legacy fbdev users. The mmap operation routes fbdev mmap requests into DRM GEM mmap and then Tegra-specific mmap setup. The allocated framebuffer is usable by the display plane paths through the same `tegra_fb_get_plane()` contract as normal KMS framebuffers.

## Risks
The code assumes `bo->vaddr` is valid when assigning `info->screen_buffer`; for page-backed BOs it explicitly vmaps, while DMA-API BOs depend on `tegra_bo_create()` providing `vaddr`. Cleanup must only vunmap mappings created here, which is guarded by `bo->pages`. Error handling after `tegra_fb_alloc()` must preserve the GEM reference rules.

## Test/build signals
Runtime signals include successful fb console allocation, working fbdev mmap, and no "failed to vmap() framebuffer" or "failed to allocate DRM framebuffer" errors. Build coverage is tied to DRM fbdev helper support in Tegra DRM.
