# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fbdev_fb.c

## Purpose
Provides low-level framebuffer BO allocation and `fb_info` mapping helpers for i915 fbdev emulation. It chooses LMEM, stolen memory, or shmem backing and maps the pinned VMA for fbcon CPU access.

## Important APIs/Data Structures
- `intel_fbdev_fb_pitch_align()` aligns fbdev pitch to 64 bytes.
- `intel_fbdev_fb_prefer_stolen()` decides whether stolen memory is acceptable based on usable size and Meteor Lake workaround.
- `intel_fbdev_fb_bo_create()` allocates a GEM object from LMEM, stolen memory, or shmem.
- `intel_fbdev_fb_bo_destroy()` releases the GEM object.
- `intel_fbdev_fb_fill_info()` fills `fb_info->fix.smem_*`, pins an iomap, and sets `screen_base`/`screen_size`.

## Control Flow
Allocation first uses local memory on discrete platforms. Otherwise it prefers stolen only if enough usable stolen memory remains and platform workarounds allow it; if stolen allocation fails or is not preferred, it falls back to shmem. Mapping fills physical/aperture addresses differently for LMEM and GGTT-backed objects, then locks the object with a ww context and pins an IO mapping.

## Dependencies
Uses i915 GEM LMEM/stolen/shmem allocation helpers, GGTT offsets, memory region metadata, `i915_vma_pin_iomap()`, DRM logging, and Linux fbdev structures.

## Integration Points
Called by `intel_fbdev.c` during fbdev framebuffer creation and probe. Its allocation choice affects stolen memory pressure for FBC and other display features.

## Risks
Choosing stolen can starve more important display features, so the heuristic requires twice the requested size. Mapping failures must propagate cleanly because fbdev cannot operate without `screen_base`. LMEM physical address calculation depends on memory-region start and DMA page address consistency.

## Test/Build Signals
Build needs i915 GEM and fbdev headers. Runtime signals include fbdev allocation logs, fallback from stolen to shmem, valid `fix.smem_start/smem_len`, successful iomap pinning, and working fbcon mmap/access on LMEM and non-LMEM systems.
