# Research: sources/linux/drivers/video/fbdev/neofb.c

## Purpose
`neofb.c` implements a PCI fbdev driver for NeoMagic display controllers from NM2070 through NM2380. It handles PCI probing, VGA/NeoMagic register programming, LCD panel detection, mode validation, palette setup, panning, DPMS blanking, and optional 2D acceleration for Neo2200-class chips.

## Important APIs/Data Structures
The driver registers a `pci_driver` named `neofb` with a NeoMagic PCI ID table. Its public fbdev surface is `neofb_ops`, including open/release, `fb_check_var`, `fb_set_par`, `fb_setcolreg`, pan, blank, sync, fillrect, copyarea, imageblit, and default IOMEM read/write/mmap helpers. Important local data is `struct neofb_par` from `<video/neomagic.h>`, which stores VGA register snapshots, panel dimensions, display selection, PLL fields, MMIO mapping, Neo2200 engine pointer, and pseudo palette. BIOS mode lookup tables map common resolutions/depths to NeoMagic BIOS mode values, and `mode800x480` provides Toshiba Libretto support.

## Control Flow
`neofb_init()` rejects disabled modesetting, parses built-in options when not modular, and registers the PCI driver. `neofb_probe()` removes conflicting apertures, enables the PCI device, allocates `fb_info`, maps MMIO, scans the monitor/panel, initializes chip limits, maps framebuffer memory, chooses an initial mode with `fb_find_mode()`, allocates a cmap, and registers the framebuffer. Mode changes flow through `neofb_check_var()` for dot-clock, LCD-size, bpp, and VRAM checks, then `neofb_set_par()` computes VGA/extended registers, configures LCD stretching or centering, programs PLL/registers, updates fixed visual/line length, and initializes Neo2200 acceleration when available. Open/release save and restore VGA state around first/last user. Removal unregisters the framebuffer and unwinds video, modedb, MMIO, and allocation resources.

## Dependencies
The file depends on PCI, fbdev, aperture removal, VGA helper APIs, I/O mapping, write-combining setup, VESA mode tables, and NeoMagic register definitions. Optional Toshiba SMM support is compiled under `CONFIG_TOSHIBA` for backlight actions during blanking.

## Integration Points
fbdev consumers interact through `/dev/fb*` operations exposed by `neofb_ops`. PCI device matching is through NeoMagic vendor/device IDs with `driver_data` carrying the fbdev acceleration type. It integrates with generic cfb helpers as fallback paths and with Linux aperture arbitration to avoid overlapping firmware/simple framebuffer ownership.

## Risks
The driver programs legacy VGA and device-specific graphics registers directly, so ordering and locking are delicate. `neo2200_sync()` can spin indefinitely while the blitter status bit remains busy. Some comments identify incomplete or risky areas, including 32 bpp, hardware cursor, FIFO wait optimization, and 24 bpp imageblit padding for narrow glyphs. Mode validation sometimes reduces requested geometry instead of returning failure, which can surprise callers.

## Test/Build Signals
Compile signals include availability of `<video/neomagic.h>`, VGA helpers, PCI support, and optional Toshiba headers. Runtime success is visible through `neofb v0.4.2` logs, panel-size detection, framebuffer registration, and correct mode/palette behavior. Hardware validation should cover each supported chip class, LCD-only/external/simultaneous output selection, Libretto 800x480, DPMS blank states, panning, and accelerated fill/copy/image operations on Neo2200 and later.
