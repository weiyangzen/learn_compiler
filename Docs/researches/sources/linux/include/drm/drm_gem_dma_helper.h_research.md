# Research: sources/linux/include/drm/drm_gem_dma_helper.h

## Purpose
`drm_gem_dma_helper.h` defines a GEM object subclass backed by DMA memory and helper APIs/macros for DMA-oriented DRM drivers.

## Important APIs/Data Structures
`struct drm_gem_dma_object` embeds `drm_gem_object` and stores DMA address, imported-buffer sg table, kernel virtual address, and non-coherent mapping flag. APIs create/free/print/get sg table/vmap/mmap DMA objects, expose `drm_gem_dma_vm_ops`, wrap GEM object funcs, create dumb buffers, import PRIME sg tables, and define driver ops/file ops macros including VMAP variants and NOMMU unmapped-area support.

## Control Flow
Drivers allocate DMA GEM objects with `drm_gem_dma_create()` or through dumb-create helpers. Object function wrappers connect base GEM callbacks to DMA-specific implementations. PRIME import converts sg tables into DMA GEM objects. File operation macros route mmap through `drm_gem_mmap()`.

## Dependencies
It includes `drm_file.h`, `drm_ioctl.h`, and `drm_gem.h`; it references dumb-create args, sg tables, VM areas, DMA addresses, and `iosys_map`.

## Integration Points
It integrates with `drm_driver.dumb_create`, PRIME import, framebuffer scanout helpers, GEM object funcs, DRM file operations, and fbdev DMA helpers.

## Risks
The sg table guarantee assumes contiguous DMA addresses for imported buffers. Drivers that need virtual addresses for imports must use the VMAP import variants. Non-coherent mappings require explicit sync via related fb DMA helpers. NOMMU handling changes file ops.

## Test/Build Signals
Tests should cover dumb create/map/mmap, vmap/vunmap, PRIME import with and without vmap requirement, non-coherent scanout sync, sg table export, and file ops on MMU/NOMMU configurations.
