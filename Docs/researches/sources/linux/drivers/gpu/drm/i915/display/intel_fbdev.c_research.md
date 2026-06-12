# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fbdev.c

## Purpose
Implements i915's fbdev emulation client. It creates or reuses a firmware framebuffer for fbcon, pins it into GGTT for CPU access, wires Linux fb_ops to DRM fb helper operations, and invalidates frontbuffer tracking when fbdev changes scanout contents.

## Important APIs/Data Structures
- `struct intel_fbdev` holds the active `intel_framebuffer`, pinned `i915_vma`, and VMA flags.
- `intelfb_ops` provides fbdev operations: deferred I/O read/write/draw helpers, DRM fb helper defaults, set-par, blank, pan-display, mmap, and destroy.
- `intel_fb_helper_funcs` hooks dirty, restore, and suspend handling.
- Public APIs: `intel_fbdev_driver_fbdev_probe()`, `intel_fbdev_setup()`, `intel_fbdev_framebuffer()`, `intel_fbdev_vma_pointer()`, and `intel_fbdev_get_map()`.

## Control Flow
Setup allocates the managed `intel_fbdev`, tries to reuse a suitable BIOS framebuffer across active CRTCs, selects a preferred bpp, and registers a DRM fbdev client. Probe validates or allocates the framebuffer, pins it to GGTT, fills `fb_info`, clears stolen-backed memory when appropriate, and records framebuffer/VMA state. fb_ops that change display content call the DRM helper and then invalidate the frontbuffer. Destroy unpins the VMA, removes the framebuffer, and releases the client.

## Dependencies
Uses DRM fb helper/client APIs, DRM GEM framebuffer helpers, i915 framebuffer creation/pinning helpers, BO mmap helpers, runtime PM wakerefs, Linux fbdev APIs, and frontbuffer tracking.

## Integration Points
Integrated with DRM client setup through `INTEL_FBDEV_DRIVER_OPS`, with boot state readout through BIOS framebuffer reuse, with GEM/VMA pinning for `screen_base`, and with frontbuffer consumers such as FBC/PSR through invalidation.

## Risks
Boot framebuffer reuse must verify all active pipes fit the chosen BO; otherwise fbcon can access invalid memory. Error paths rely on object/framebuffer lifetime and VMA unpinning; the code intentionally leaks no VMA pin after destroy. Stolen memory is not hibernation-restored, so resume clears stolen-backed fbdev buffers.

## Test/Build Signals
Build depends on `CONFIG_DRM_FBDEV_EMULATION`. Runtime signals include successful fbcon bring-up, BIOS fb reuse or allocation logs, valid `fb_info->screen_base`, mmap working through fbdev, suspend/resume clearing behavior, and frontbuffer invalidations after fbdev writes/pans/blanks.
