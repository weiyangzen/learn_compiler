# Research: sources/linux/drivers/gpu/drm/xe/display/intel_fbdev_fb.c

## Purpose
This file implements Xe-specific fbdev framebuffer allocation, pitch alignment, destruction, and `fb_info` population for Intel display fbdev emulation.

## Important APIs/data structures
- `intel_fbdev_fb_pitch_align()` aligns fbdev stride to `XE_PAGE_SIZE`.
- `intel_fbdev_fb_prefer_stolen()` decides whether stolen memory is appropriate for fbdev.
- `intel_fbdev_fb_bo_create()` allocates a pinned, mapped Xe BO for fbdev, preferring stolen memory when safe and falling back to VRAM/system placement flags.
- `intel_fbdev_fb_bo_destroy()` unpins and unmaps the fbdev BO.
- `intel_fbdev_fb_fill_info()` fills `fix.smem_start`, `fix.smem_len`, `screen_base`, and `screen_size`.

## Control flow
Framebuffer creation first checks whether stolen memory exists, is not discrete VRAM, is not blocked by workaround `22019338487_display`, and is at least twice the requested fbdev size. If stolen allocation fails or is not preferred, it allocates a GGTT-visible WC BO, using VRAM on discrete GPUs. Fill-info then maps BO placement to either stolen I/O offset, PCI BAR2 plus BO address, or a placeholder system-memory address.

## Dependencies
The file depends on Linux fbdev types, Xe BO allocation and mapping helpers, stolen-memory manager helpers, and Xe workaround metadata from generated OOB headers.

## Integration points
It is wired through the Intel fbdev support used by `xe_display_driver_set_hooks()` when fbdev emulation is enabled. `xe_initial_plane.c` calls `intel_fbdev_fb_prefer_stolen()` when deciding whether to preserve an inherited stolen framebuffer.

## Risks
The file comments note that 4K pitch alignment is a workaround for a pin-count underflow problem if i915's 64-byte alignment is used. System-memory `smem_start` is explicitly fictional for physical access. Stolen allocation policy trades fbdev convenience against preserving stolen memory for FBC and other display uses.

## Test/build signals
Build coverage requires fbdev emulation paths and Xe BO helpers. Runtime signals include allocation logs indicating stolen or fallback placement, a valid non-null `screen_base`, correct fbcon rendering, and clean unpin/unmap during fbdev teardown.
