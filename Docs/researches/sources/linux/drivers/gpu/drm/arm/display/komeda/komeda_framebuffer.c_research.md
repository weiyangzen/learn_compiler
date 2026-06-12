# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.c

## Purpose
This file implements Komeda framebuffer creation, size/alignment validation, pixel-address calculation, and layer capability checks for DRM framebuffers.

## Important APIs/data structures
Exported APIs are `komeda_fb_create()`, `komeda_fb_check_src_coords()`, `komeda_fb_get_pixel_addr()`, and `komeda_fb_is_layer_supported()`. It constructs `struct komeda_fb`, which extends `drm_framebuffer` with format caps, VA/IOMMU flag, AFBC aligned dimensions, AFBC payload offset, and minimum AFBC size.

## Control flow
Framebuffer creation allocates `komeda_fb`, looks up format caps from the device table, fills the DRM framebuffer struct, then follows either AFBC size validation or linear/non-AFBC validation. AFBC validation checks block layout, header alignment, computed body offset, bpp, and GEM size. Linear validation checks source coordinate alignment, per-plane GEM lookup, bus-width pitch alignment, minimum object size, and three-plane pitch consistency. Successful creation initializes DRM framebuffer callbacks.

## Dependencies
It depends on DRM device, GEM DMA, framebuffer helper, format metadata, Linux overflow helpers, `komeda_format_caps`, and `komeda_dev`.

## Integration points
`komeda_kms.c` registers `komeda_fb_create()` in mode config. Plane and pipeline validation use `komeda_fb_check_src_coords()`, `komeda_fb_get_pixel_addr()`, and `komeda_fb_is_layer_supported()`. D71 layer update writes addresses and format IDs derived from `komeda_fb`.

## Risks
Error paths must release any GEM objects already looked up; early linear validation failures after assigning `fb->obj[i]` are sensitive. AFBC size math must avoid overflow and match hardware header/body layout. `komeda_fb_get_pixel_addr()` returns a DMA address but uses `-EINVAL` as an address-shaped error for invalid plane.

## Test/build signals
Signals include framebuffer creation for linear and AFBC buffers, rejection of bad pitch/offset/object-size/source alignment, correct display addresses for multi-plane formats, and no GEM reference leaks on failed `ADDFB2`.
