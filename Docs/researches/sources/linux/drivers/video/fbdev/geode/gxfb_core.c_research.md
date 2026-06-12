# Research: sources/linux/drivers/video/fbdev/geode/gxfb_core.c

## Purpose
This file is the fbdev PCI core for AMD Geode GX. It handles PCI BAR mapping, framebuffer registration, mode selection, palette routing, suspend/resume entry points, and module/boot options, while delegating hardware programming to the GX helper functions declared in `gxfb.h`.

## Important APIs/data structures
- `gx_modedb[]` and `gx_dcon_modedb[]` describe normal VESA modes and the OLPC DCON-only 1200x900 mode.
- `get_modedb()` switches the mode database based on `olpc_has_dcon()`.
- `gxfb_check_var()` validates resolution, bpp, and framebuffer fit using `gx_line_delta()`.
- `gxfb_set_par()`, `gxfb_setcolreg()`, and `gxfb_blank()` are fbdev callbacks that invoke `gx_set_mode()`, `gx_set_hw_palette_reg()`, and `gx_blank_display()`.
- `gxfb_map_video_memory()` maps BAR3 video processor, BAR2 display controller, BAR1 graphics processor, and BAR0 framebuffer memory.
- `gxfb_suspend()` and `gxfb_resume()` call `gx_powerdown()`/`gx_powerup()` under `console_lock()`.

## Control flow
Initialization registers a PCI driver unless `fb_modesetting_disabled("gxfb")` or boot option parsing disables it. Probe removes conflicting apertures, initializes `fb_info`, maps all PCI regions, detects flat-panel-vs-CRT mode via `MSR_GX_GLD_MSR_CONFIG`, selects an OLPC or default mode database, clears VRAM, validates/programs the mode, sets VT-switch suspend policy, registers fbdev, and stores driver data. Remove reverses registration, mappings, regions, cmap, and allocation. Suspend saves and powers down hardware, and resume restores it before lifting fbdev suspend.

## Dependencies
The code depends on PCI, fbdev, console locking, PM sleep hooks, aperture helpers, CS5535 MSRs, x86 MSR access, and OLPC DCON detection. Hardware-specific mode, palette, blanking, and PM logic comes from the `video_gx.c` and `suspend_gx.c` side of the Geode GX driver.

## Integration points
The PCI ID table binds `PCI_VENDOR_ID_NS`/`PCI_DEVICE_ID_NS_GX_VIDEO`. Module parameters are `mode_option`, `vram`, and `vt_switch`. The BAR contract documented in the file header is a key firmware/BIOS integration point: framebuffer, GP, DC, and VP registers must appear as expected virtual PCI BARs.

## Risks
The driver assumes firmware-created PCI BAR layout and a default 16 MiB framebuffer when `vram` is unset. Error unwinding is manual and can leak resources if future mappings are added without matching cleanup. Timing validation is incomplete. OLPC DCON mode handling can restrict usable modes to a single entry.

## Test/build signals
Build signals include successful linkage with `gxfb.h` helpers and PM functions. Runtime signals are a logged video-memory size, successful framebuffer registration, correct CRT/flat-panel selection from MSR state, working mode changes in 8/16/32 bpp, and suspend/resume returning through `gx_powerup()` without error.
