# Research: sources/linux/drivers/video/fbdev/controlfb.c

## Purpose
This file implements the PowerMac "control" display adapter fbdev driver. It discovers the Open Firmware node, maps VRAM/control/RADACAL colormap registers, computes hardware timing and clock parameters from fbdev modes, initializes a default Mac video mode, and registers the framebuffer.

## Important APIs and Data Structures
`struct fb_par_control` holds the active mode's geometry, color mode, register values, pitch, panning offsets, and sync flags. `struct fb_info_control` wraps `struct fb_info` with mapped register pointers, physical resource ranges, VRAM size, pseudo-palette, and current `par`. `controlfb_ops` provides check/set mode, color register, pan, blank, I/O-memory read/write/draw defaults, and a custom mmap policy.

## Control Flow
`control_init()` parses `video=controlfb` options, finds the `control` OF node, and calls `control_of_init()`. Initialization requests and maps memory resources, probes VRAM size, initializes `fb_info`, selects vmode/cmode from boot options, NVRAM, or monitor sense, converts Mac mode data into `fb_var_screeninfo`, calls `fb_set_var()`, and registers the framebuffer. Mode setting converts var-to-par, computes dot-clock parameters, writes control/RADACAL registers, and updates fixed screen metadata.

## Dependencies
The driver depends on PowerMac OF address discovery, Mac mode helpers, optional NVRAM, monitor sense mapping, I/O memory mapping, fbdev core/cmap helpers, generic I/O-memory drawing helpers, and architecture cache-control helpers for VRAM mapping.

## Integration Points
It registers via `device_initcall()` rather than a modern platform driver. It integrates with fbdev through `register_framebuffer()`, with boot parameters via `fb_get_options("controlfb")`, and with Mac display conventions through `mac_vmode_to_var()`, `mac_var_to_vmode()`, and monitor sense handling.

## Risks
The hardware register programming is timing-sensitive and relies on legacy PowerMac resource layout, including a hard-coded RADACAL cmap address. VRAM size probing writes test patterns. The code appears to call `fb_alloc_cmap()` twice during info initialization, which is suspicious and may leak or mask failures. Panning alignment and custom mmap caching must match hardware requirements.

## Test and Build Signals
Build coverage requires PowerMac/OF support, fbdev, Mac video mode helpers, and I/O-memory helpers. Runtime signals include a detected monitor sense value, fallback to 640x480x8 when requested modes fail, successful `/proc/fb` registration as `control`, correct cmap updates, panning alignment, and working framebuffer/mmio mmap cache attributes.
