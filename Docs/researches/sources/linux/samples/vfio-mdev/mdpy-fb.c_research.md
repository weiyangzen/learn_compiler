# Research: sources/linux/samples/vfio-mdev/mdpy-fb.c

## Purpose
Provide a framebuffer driver for the mdpy mediated virtual PCI display device.

## Important APIs/Data Structures
Uses `fb_fix_screeninfo`, `fb_var_screeninfo`, `fb_info`, `fb_ops`, pseudo palette storage in `struct mdpy_fb_par`, and PCI IDs/config offsets from `mdpy-defs.h`.

## Control Flow
Probe enables the PCI device, requests regions, reads format/width/height from config space, validates XRGB8888 and sane dimensions, allocates `fb_info`, maps BAR0 framebuffer memory, initializes fixed and variable screen info, registers the framebuffer, and stores driver data. Remove unregisters the framebuffer, unmaps BAR0, releases regions, and disables PCI.

## Dependencies
Depends on PCI, fbdev, I/O memory mapping, DRM fourcc definitions, and the mdpy virtual PCI device contract.

## Integration Points
Acts as a guest/consumer driver for the mdpy mediated display's virtual PCI BAR and config-space mode fields.

## Risks
Only XRGB8888 is accepted. The framebuffer is simple packed pixels with no acceleration or mode switching.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_VFIO_MDEV_MDPY_FB`; runtime success logs an `fbN` registration for a matching mdpy PCI device.
