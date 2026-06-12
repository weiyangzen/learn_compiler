# Research: sources/linux/drivers/gpu/drm/sysfb/corebootdrm.c

## Purpose
This file implements a DRM/KMS driver for framebuffers described by coreboot. It wraps a pre-initialized firmware scanout buffer in a DRM device using the shared sysfb helper pipeline.

## Important APIs/Data Structures
`struct corebootdrm_device` embeds `struct drm_sysfb_device` and owns primary plane, CRTC, encoder, connector, and native/emulated format list. Coreboot parsing helpers validate `struct lb_framebuffer` dimensions, pitch, physical address, color masks, and orientation.

## Control Flow
Probe allocates a managed DRM device, validates coreboot platform data, derives format/width/height/pitch/size/address/orientation, checks the platform memory resource contains the framebuffer aperture, acquires the aperture, maps the framebuffer write-combined, initializes KMS objects, registers the DRM device, and starts DRM client setup. Remove unplugs the DRM device.

## Dependencies
It depends on coreboot framebuffer platform data, aperture helpers, DRM GEM shmem and fbdev shmem helpers, DRM atomic/KMS helpers, and shared `drm_sysfb_helper` plane/CRTC/connector functionality.

## Integration Points
The platform driver binds to `"coreboot-framebuffer"`. Mode configuration uses common sysfb helpers for fixed modes, format-list construction, shadow-plane blits, and connector modes. Orientation is passed to `drm_connector_set_panel_orientation_with_quirk()`.

## Risks
Firmware-provided physical address and resource bounds must be validated carefully to avoid mapping outside the framebuffer. Some memory resources may not be claimable, so the driver warns and proceeds with the original resource. Unsupported or wrongly reported pixel masks prevent probe.

## Test/Build Signals
Build requires `DRM_COREBOOTDRM`, coreboot framebuffer support, and DRM sysfb helper. Runtime signals are successful binding to coreboot framebuffer data, aperture acquisition, fixed-mode connector exposure, and visible console/client scanout.
