# Research: sources/linux/drivers/video/fbdev/geode/lxfb_core.c

## Purpose
This file is the fbdev PCI core for AMD Geode LX graphics. It handles mode database selection, fbdev callbacks, PCI resource mapping, output-option parsing, framebuffer registration, and PM callback wiring.

## Important APIs/data structures
- `geode_modedb[]` contains a large fixed set of supported modes through 1920x1440.
- `olpc_dcon_modedb[]` provides the OLPC DCON 1200x900 mode.
- `lxfb_check_var()` validates pixclock, maximum resolution, bpp, and framebuffer memory using `lx_get_pitch()`.
- `lxfb_set_par()`, `lxfb_setcolreg()`, and `lxfb_blank()` call into `lx_set_mode()`, `lx_set_palette_reg()`, and `lx_blank_display()`.
- `lxfb_map_video_memory()` requests and maps BAR0 framebuffer, BAR1 GP, BAR2 DC, and BAR3 VP, then programs `DC_GLIU0_MEM_OFFSET`.
- `lxfb_suspend()`/`lxfb_resume()` wrap `lx_powerdown()`/`lx_powerup()` under `console_lock()`.

## Control flow
Module init checks `fb_modesetting_disabled("lxfb")`, parses built-in options, and registers the PCI driver. Probe allocates `fb_info`, maps video memory and control registers, builds `par->output` from `nopanel` and `nocrt`, selects the normal or OLPC mode database, finds a mode, optionally clears VRAM, validates/programs the mode, configures VT-switch policy, and registers fbdev. Remove unregisters fbdev and unmaps/releases all BARs. PM callbacks save or restore the LX hardware state through the ops file.

## Dependencies
The file depends on PCI, aperture helpers, fbdev, console/PM helpers, OLPC DCON detection, and `lxfb.h` for private state and hardware operations. It relies on `lxfb_ops.c` for framebuffer-size discovery, mode programming, palette programming, blanking, and PM restoration.

## Integration points
The PCI ID table binds `PCI_VENDOR_ID_AMD`/`PCI_DEVICE_ID_AMD_LX_VIDEO`. Module parameters are `mode_option`, `vram`, and `vt_switch`; built-in options additionally parse `noclear`, `nopanel`, and `nocrt`. fbdev integration is through `FB_DEFAULT_IOMEM_OPS`, `register_framebuffer()`, `fb_alloc_cmap()`, and `fb_find_mode()`.

## Risks
`lxfb_map_video_memory()` has a staged resource acquisition flow where failed later mappings return immediately and rely on probe error cleanup. There is no detailed timing validation beyond fixed mode tables and pixclock nonzero. `nopanel` plus `nocrt` can produce an empty output mask, leaving later programming paths with no active display target. `ioremap()` is used for VRAM rather than write-combining mapping in this file.

## Test/build signals
Build must include both `lxfb_core.c` and `lxfb_ops.c`. Runtime signals include BAR mapping success, a logged memory size, framebuffer registration, mode changes across 8/16/32 bpp, output option behavior, and successful suspend/resume through `lx_powerup()`.
