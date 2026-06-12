# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_gem.h

## Purpose
Declares the OMAP DRM GEM interface shared by the driver implementation, framebuffer/plane code, PRIME dma-buf code, debug paths, and userspace-facing dumb-buffer helpers.

## Important APIs/data structures
- Forward declares DRM, dma-buf, page, VMA, seq-file, and OMAP GEM size types to keep consumers decoupled from `omap_gem.c` internals.
- Exposes lifecycle APIs: `omap_gem_init()`, `omap_gem_deinit()`, and optional `omap_gem_resume()`.
- Exposes object creation APIs: `omap_gem_new()`, `omap_gem_new_dmabuf()`, `omap_gem_new_handle()`, and `omap_gem_vaddr()`.
- Exposes mmap, dumb-buffer, PRIME, pinning, DMA sync, page, SG, flags, rotated-address, and tiled-stride helpers.

## Control flow
This header has no runtime control flow. It defines the call surface used by other OMAP DRM modules: create a GEM object, optionally create a handle, map it, pin it for scanout or DMA, sync it for CPU/device access, export/import it through PRIME, and release pin/SG/page references.

## Dependencies
Includes only Linux type and MM type declarations, and forward declares most structures. Function signatures depend on DRM core types, dma-buf types, Linux page/VMA types, and `union omap_gem_size` from the OMAP DRM headers.

## Integration points
`omap_gem_dmabuf.c` uses the PRIME, mmap-size, page, SG, and flags declarations. Framebuffer and plane paths use pinning, rotated DMA addresses, strides, and page access. Driver setup/shutdown paths call init/deinit and PM resume. Userspace dumb-buffer IOCTL implementations are declared here for the driver file operations.

## Risks
The header exposes low-level helpers whose contracts are enforced in `omap_gem.c`, not in types. Callers must balance `omap_gem_pin()` with `omap_gem_unpin()` and `omap_gem_get_sg()` with `omap_gem_put_sg()`. `omap_gem_get_pages()` has a `remap` parameter with different locking/context assumptions that callers must respect.

## Test/build signals
Compilation validates that all OMAP DRM users agree on the exported signatures. Feature coverage depends on `CONFIG_PM`, `CONFIG_DEBUG_FS`, and `CONFIG_DRM_FBDEV_EMULATION` guards matching the implementation and call sites.
