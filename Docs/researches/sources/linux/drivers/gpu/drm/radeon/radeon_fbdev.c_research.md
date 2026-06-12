# Research: sources/linux/drivers/gpu/drm/radeon/radeon_fbdev.c

## Purpose
`radeon_fbdev.c` implements the DRM fbdev emulation backend for Radeon. It allocates a pinned VRAM framebuffer object, creates a DRM framebuffer around it, maps it for CPU access, wires fbdev operations, handles runtime-PM references for fbdev open/release, and exposes the framebuffer memory layout to fbcon.

## Important APIs and Data Structures
- `radeon_fbdev_driver_fbdev_probe()` is the fbdev probe entry point used by Radeon fbdev driver ops.
- `radeon_fbdev_create_pinned_object()` creates, optionally tiles, pins, and maps the backing GEM/BO.
- `radeon_fbdev_destroy_pinned_object()` unmaps, unpins, unreferences, and releases the backing object.
- `radeon_fbdev_fb_ops` supplies fbdev operations, default I/O memory ops, DRM fb helper ops, and destroy handling.
- `struct drm_mode_fb_cmd2`, `struct drm_fb_helper`, `struct fb_info`, `struct drm_framebuffer`, and `struct radeon_bo` are the core objects connected here.

## Control Flow
Probe receives desired surface dimensions/depth, forces AVIVO 24 bpp requests to 32 bpp, computes a DRM pixel format, allocates a pinned GEM object in VRAM with pitch aligned by `radeon_align_pitch()`, creates a `struct drm_framebuffer` through `radeon_framebuffer_init()`, fills fb helper state, assigns fb ops, fills `fb_info`, computes physical aperture offset from the BO GPU address, sets `screen_base` to the mapped BO pointer, clears the framebuffer with `memset_io()`, and logs mapping details.

Open takes a runtime PM reference unless the error is the special `-EACCES` case tolerated by the code path. Release drops the runtime PM reference. Destroy finalizes the helper, unregisters and cleans the framebuffer, frees the framebuffer struct, destroys the pinned BO, and releases the DRM client.

## Dependencies
The file depends on Linux fb, PCI, runtime PM, VGA switcheroo includes, and DRM fb helper/framebuffer/GEM framebuffer APIs. Radeon dependencies include GEM object creation, BO reserve/pin/unpin/kmap/kunmap, tiling flags, pitch alignment, framebuffer initialization, ASIC generation macros, and memory-controller aperture fields.

## Integration Points
`radeon_drv.c` includes Radeon fbdev driver ops in `kms_driver`. `radeon_display.c` provides `radeon_framebuffer_init()`. `radeon_gem.c` provides `radeon_gem_object_create()` and `radeon_align_pitch()`. Suspend/resume code in `radeon_device.c` treats fb helper GEM objects specially and avoids unpinning kernel fb objects during suspend.

## Risks
The fbdev object is intentionally pinned in VRAM; leaks or failed destroy paths can permanently consume visible memory. Pitch, height alignment, and endian tiling swap flags must match hardware scanout requirements. Runtime PM reference imbalance in fb open/release would block autosuspend or access a powered-down device. The code sets `skip_vt_switch = false` because resume is fragile, so changing that behavior can affect console recovery after suspend.

## Test and Build Signals
Build should cover big-endian configurations and fbdev helper enabled builds. Runtime signals include successful fbcon allocation, correct pitch/depth logs, visible console output, working blank/open/release across runtime PM, clean unload without pinned BO warnings, and suspend/resume restoring the console.
