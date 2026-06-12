# Research: sources/linux/drivers/gpu/drm/sysfb/ofdrm.c

## Purpose
This file implements a DRM/KMS driver for Open Firmware display nodes, mainly for PPC systems and firmware-initialized display hardware.

## Important APIs/Data Structures
`struct ofdrm_device` embeds `struct drm_sysfb_device`, stores optional colormap MMIO, EDID buffer, and KMS objects. `enum ofdrm_model` classifies hardware models such as Mach64, Rage128, Radeon, GXT2000, AVIVO, and QEMU. `struct ofdrm_device_funcs` supplies model-specific colormap mapping and write callbacks.

## Control Flow
Probe allocates the DRM device, optionally enables an associated PCI device, identifies the display model from OF node names/compatibles and PCI IDs, reads width/height/depth/linebytes/endian properties, derives DRM format, heuristically locates the framebuffer resource and base address, acquires/maps the aperture, maps model-specific colormap registers when possible, reads optional EDID, initializes shared sysfb fields, creates KMS plane/CRTC/encoder/connector objects, enables gamma color management if a colormap exists, registers the device, and starts client setup.

## Dependencies
It depends on Open Firmware address/property APIs, optional PCI support, aperture helpers, DRM color management, EDID, GEM shmem/fbdev helpers, and shared sysfb modeset helpers.

## Integration Points
The platform driver binds to OF nodes compatible with `"display"` under the `"of-display"` driver name. It integrates with shared sysfb helpers for framebuffer blits and fixed modes, while adding OF-specific resource discovery and hardware palette programming.

## Risks
Framebuffer address discovery is explicitly heuristic because OF does not provide a universal standard. Colormap support is hardware-specific and may fail without aborting probe, leaving gamma unavailable. Endianness translation must match firmware scanout byte order. The `is_avivo()` condition contains a constant comparison form that should be reviewed if AVIVO matching changes.

## Test/Build Signals
Build coverage needs OF/PPC or COMPILE_TEST and optional PCI paths. Runtime validation should cover fixed-mode output, endian formats, EDID property handling, each supported colormap family where hardware is available, and native-driver takeover via aperture acquisition.
