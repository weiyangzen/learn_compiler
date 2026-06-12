# Research: sources/linux/drivers/video/fbdev/cirrusfb.c

## Purpose
This file implements the accelerated fbdev driver for Cirrus Logic graphics chips on PCI and Amiga Zorro systems. It discovers supported boards, maps framebuffer/register apertures, programs VGA/Cirrus timing registers, exposes fbdev operations, and optionally uses the chip blitter for fills, copies, and image blits.

## Important APIs and Data Structures
The central private state is `struct cirrusfb_info`, stored in `fb_info->par`, with board type, register base, Laguna MMIO, pseudo-palette, and an unmap callback. Board metadata lives in `cirrusfb_board_info`, PCI IDs in `cirrusfb_pci_table`, and Zorro board layouts in `struct zorrocl` entries. The exported user-facing interface is `cirrusfb_ops`, including mode validation, `set_par`, color register updates, panning, blanking, accelerated drawing, sync, read/write defaults, and mmap defaults.

## Control Flow
`cirrusfb_init()` rejects disabled modesetting, parses `video=cirrusfb` options for built-in use, then registers Zorro and/or PCI drivers. Probe allocates `fb_info`, determines board type and aperture addresses, maps VRAM/registers, initializes chip-specific state, calls `cirrusfb_register()`, finds an initial mode, validates it, and registers the framebuffer. Mode changes run through `cirrusfb_check_var()`, timing/pixclock checks, `cirrusfb_set_par_foo()`, palette setup, and monitor blank/unblank programming.

## Dependencies
The driver depends on fbdev core APIs, PCI, optional Zorro, VGA register helpers, aperture conflict removal, I/O memory accessors, fb mode parsing, generic I/O-memory fb operations, and architecture-specific legacy VGA/Zorro mapping behavior.

## Integration Points
It plugs into fbdev through `register_framebuffer()` and supplies accelerated operations directly to fbcon and user ioctls. `fb_get_options()`/`fb_modesetting_disabled()` connect boot parameters to probe behavior. The generic `__FB_DEFAULT_IOMEM_OPS_*` macros provide standard read/write/mmap paths around its hardware-specific drawing hooks.

## Risks
Register programming is highly board-specific and includes legacy VGA assumptions. PCI probing maps Laguna MMIO even when regular VGA register access is forced. The global `opencount` and `release_io_ports` state can be fragile across multiple devices. Acceleration must respect `noaccel`, Laguna exclusions, clipping, and `fb_sync()` waits or corruption/hangs are possible.

## Test and Build Signals
Build coverage needs `CONFIG_FB`, `CONFIG_PCI` and/or `CONFIG_ZORRO`, plus the fb I/O-memory helper selections used by the driver. Runtime signals include successful `/dev/fb*` registration, accepted `mode_option`, correct cmap/pseudo-palette behavior at 8/16/32 bpp, working pan/blank, and no blitter timeouts during fbcon scrolling or image blits.
