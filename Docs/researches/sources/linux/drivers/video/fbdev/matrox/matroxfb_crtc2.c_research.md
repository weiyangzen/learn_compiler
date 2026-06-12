# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_crtc2.c

## Purpose
This file implements the optional secondary-head fbdev device for Matrox G400-class CRTC2 hardware. It reserves or borrows video memory from the primary framebuffer, registers a second `fb_info`, programs CRTC2 timing registers, and proxies shared output/vsync ioctls through the primary device.

## Important APIs and Data Structures
The module registers a `struct matroxfb_driver` named `"Matrox G400 CRTC2"` with `matroxfb_register_driver()`. Per-secondary state is `struct matroxfb_dh_fb_info` from `matroxfb_crtc2.h`. Important functions include `matroxfb_dh_setcolreg()`, `matroxfb_dh_restore()`, `matroxfb_dh_disable()`, `matroxfb_dh_pan_var()`, `matroxfb_dh_decode_var()`, `matroxfb_dh_open()`, `matroxfb_dh_release()`, `matroxfb_dh_set_par()`, `matroxfb_dh_ioctl()`, `matroxfb_dh_regit()`, `matroxfb_crtc2_probe()`, and `matroxfb_crtc2_remove()`. The `mem` module parameter controls reserved secondary framebuffer memory.

## Control Flow
Module init checks `matrox_crtc2fb` options and registers the Matrox subdriver. Probe rejects devices without `devflags.crtc2`, allocates secondary state, links it to the primary, reserves memory, initializes fixed info, registers the second framebuffer, and installs it into `minfo->crtc2.info` under lock. Secondary mode setting validates only 16 and 32 bpp modes, computes CRTC2 timing, invokes output compute hooks for outputs routed to CRTC2, either programs registers with `matroxfb_dh_restore()` or disables CRTC2, refreshes DAC1064 global output state, and runs output program/start hooks. Removal deregisters the framebuffer, returns borrowed memory, and frees state.

## Dependencies
The file depends on Matrox base, CRTC2 header, MAVEN/output support, DAC1064 global restore helpers, Matrox timing conversion from misc code, fbdev APIs, module parameters, user-copy helpers, and Matrox output ioctl constants from `linux/matroxfb.h`.

## Integration Points
It integrates through the base driver's subdriver registry and shares the primary `matrox_fb_info`, MMIO mapping, IRQ/vsync infrastructure, output routing array, and video memory. Base code calls `update_crtc2()` when primary panning must stay compatible with the secondary head. Ioctls for output mode and enumeration are partially delegated to the primary fbdev.

## Risks
CRTC2 supports only 16 and 32 bpp in this file, and its mode must fit the reserved memory. Memory borrowing reduces primary usable VRAM and must be restored on deregistration. Output routing can conflict with DFP/panellink and CRTC1 ownership. Interlaced modes require special field start-address handling. Several comments note incomplete blanking behavior and internal consistency checks that predict crashes if `crtc2.info` mismatches during unload.

## Test and Build Signals
Build coverage requires configurations that include CRTC2 support and DAC1064 globals. Runtime signals include secondary framebuffer registration logs, successful 16/32 bpp mode setting, output routing to CRTC2, panning updates, `FBIOGET_VBLANK` and `FBIO_WAITFORVSYNC` operation, and clean module unload with borrowed memory returned.
