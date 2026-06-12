# Research: sources/linux/drivers/video/fbdev/sunxvr2500.c

## Purpose
`sunxvr2500.c` is the fbdev PCI driver for Sun 3DLABS XVR-2500 and related boards on sparc64. It exposes the framebuffer aperture as a simple packed-pixel fbdev device, using Open Firmware properties for display geometry.

## Important APIs/Data Structures
`struct s3d_info` keeps the `fb_info`, `pci_dev`, mapped framebuffer address, physical base, OF node, width, height, depth, computed framebuffer size, and pseudo palette. `s3d_get_props()` reads OF `width`, `height`, and `depth`; `s3d_set_fbinfo()` initializes fbdev fixed/variable fields; `s3d_setcolreg()` updates pseudo-palette entries with the device's byte layout.

The PCI match table covers multiple 3DLABS device ids from `0x002c` through `0x0033`. `s3d_ops` uses default I/O-memory fbdev operations plus palette setup.

## Control Flow
`s3d_init()` respects generic modesetting disable and `s3d` fb options, then registers the PCI driver at device-init time. Probe removes conflicting apertures, enables the PCI device, allocates `fb_info`, resolves the OF node, requests PCI region 1 as the framebuffer, validates firmware geometry, computes pitch from width and depth instead of trusting the firmware `linebytes`, maps the aperture with `ioremap()`, allocates the color map, registers the framebuffer, and saves drvdata.

Error paths unwind mapping, PCI region, framebuffer allocation, and PCI enablement. The file does not define a PCI remove callback, and the driver suppresses bind attributes.

## Dependencies
The driver depends on PCI, aperture conflict removal, fbdev core, Open Firmware lookup from PCI devices, and standard MMIO mapping. It uses default fbdev IOMEM helpers rather than hardware acceleration.

## Integration Points
The module/device-init path registers a PCI driver named `s3d`. Integration with firmware happens through `pci_device_to_OF_node()` and OF geometry properties. Userspace receives a framebuffer named `s3d`, with `fix.smem_start`, `smem_len`, `line_length`, visual type, and color fields populated from probe.

## Risks
The driver intentionally ignores possibly wrong firmware `linebytes` and computes pitch from width/depth; this is correct for known hardware but risky for unusual layouts. Unsupported or unexpected depth values can leave `line_length` unset. Lack of dynamic remove makes it suitable for boot-attached hardware rather than hot-unbind. The pseudo-palette byte ordering is device-specific and easy to regress.

## Test/Build Signals
Build needs PCI, OF-on-PCI, aperture helpers, and fbdev. Runtime validation should cover all matched 3DLABS ids, missing OF node failure, OF width/height/depth parsing, region 1 reservation, pitch calculation for 8/16/24/32 bpp, pseudo-palette colors, fbdev registration, mmap/read/write, and behavior when `fb_modesetting_disabled("s3d")` or `fb_get_options("s3d")` disables probe.
