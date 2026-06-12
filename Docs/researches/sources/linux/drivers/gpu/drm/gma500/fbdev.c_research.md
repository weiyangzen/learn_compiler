# Research: sources/linux/drivers/gpu/drm/gma500/fbdev.c

## Purpose
This file implements fbdev emulation support for GMA500 using a stolen-memory GEM framebuffer and custom mmap fault handling.

## Important APIs/Data Structures
The exported function is `psb_fbdev_driver_fbdev_probe`. Local structures include `psb_fbdev_vm_ops`, `psb_fbdev_fb_ops`, and an empty `psb_fbdev_fb_helper_funcs`. The probe path uses `struct drm_fb_helper`, `struct drm_client_buffer`, `struct fb_info`, and `struct psb_gem_object`.

## Control Flow
The fbdev probe normalizes 24 bpp requests to 32 bpp, computes fourcc/pitch/size with 64-byte pitch alignment, allocates a stolen GEM object, creates a GEM handle, creates a DRM client framebuffer, fills fbdev info, maps `screen_base` directly to stolen VRAM, initializes fixed fb fields, clears the framebuffer, and drops temporary handle/object references. If allocation fails with `-EBUSY` at high bpp, it retries as 16 bpp. mmap installs VM ops that map physical stolen pages with noncached protection.

## Dependencies
It depends on Linux fbdev APIs, DRM fb helper/client buffer APIs, DRM framebuffer helpers, PCI resource data, GMA GEM allocation, and `drm_psb_private` VRAM mappings.

## Integration Points
The Makefile includes this object only under `CONFIG_DRM_FBDEV_EMULATION`. The DRM driver outside this subset calls this probe through fbdev helper setup. GEM and GTT code provide the stolen allocation and offsets used by fbdev.

## Risks
The mmap fault handler inserts a range of PFNs per fault and assumes contiguous stolen memory. fbdev uses stolen memory directly, so stolen allocation pressure can force bpp fallback or fail console setup. Destroy ordering deletes the DRM client buffer and releases the DRM client after fb helper finalization.

## Test/Build Signals
Build signals require fbdev emulation config. Runtime signals include fbdev console creation, fallback to 16 bpp when 32 bpp stolen allocation is busy, successful mmap of `/dev/fb*`, cleared framebuffer memory, and no leaks on fb destroy.
