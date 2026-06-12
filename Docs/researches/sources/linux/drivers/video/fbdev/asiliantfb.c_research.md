# Research: sources/linux/drivers/video/fbdev/asiliantfb.c

## Purpose
`asiliantfb.c` implements a PCI framebuffer driver for Asiliant/Chips 69000-series display chips. It maps the framebuffer/MMIO aperture, initializes VGA-compatible and extended C&T registers, validates simple packed-pixel modes, programs dot clocks and CRTC timing, handles palette/pseudo-palette updates, and registers a built-in fbdev device.

## Important APIs/Data Structures
The driver uses `struct fb_info` with a 16-entry pseudo-palette allocated as private framebuffer data. `asiliantfb_fix` describes a 2 MB packed-pixel framebuffer, and `asiliantfb_var` provides the default 640x480x8 mode. Register helper functions `mm_write_xr`, `mm_write_fr`, `mm_write_cr`, `mm_write_gr`, `mm_write_sr`, and `mm_write_ar` write indexed MMIO registers relative to `screen_base + 0x400000`. `chips_init_reg` arrays encode startup values for sequencer, graphics, attribute, CRTC, flat-panel, and extended registers. `asiliantfb_ops` supplies default I/O memory fbops plus check/set mode and colormap callbacks.

## Control Flow
`asiliantfb_init()` checks `fb_modesetting_disabled("asiliantfb")`, honors `fb_get_options()`, and registers a PCI driver. Probe removes conflicting apertures, verifies BAR0 memory resources, requests the memory region, allocates `fb_info`, maps 8 MB of device memory, writes PCI command/configuration and an initial MMIO byte, then calls `init_asiliant()`. Initialization fills fixed/variable screen info, allocates a 256-color cmap, registers the framebuffer, writes an enable byte, and runs `chips_hw_init()` over all static register tables. Mode validation checks nonzero pixclock, dot-clock range, forces virtual resolution equal to visible resolution, and sets color bitfields for 8, 16, or 24 bpp. Mode setting computes PLL values, programs color depth, line length, visual type, clock registers, and timing registers.

## Dependencies
The driver depends on PCI, aperture conflict removal, memory resource reservation, MMIO accessors, fbdev cmap/core APIs, and generic I/O-memory framebuffer helpers selected by Kconfig. Kconfig makes `FB_ASILIANT` built-in only with `(FB = y) && PCI` and selects `FB_IOMEM_HELPERS`.

## Integration Points
The PCI ID table matches `PCI_VENDOR_ID_CT` and `PCI_DEVICE_ID_CT_69000`. The fbdev core enters through `asiliantfb_ops`. Hardware integration is through BAR0, with MMIO registers located inside the mapped framebuffer aperture. Palette writes go to DAC registers at offsets `0x790/0x791`, while truecolor modes update `pseudo_palette` for fbcon and generic drawing paths.

## Risks
The driver maps a fixed 8 MB aperture while advertising 2 MB of framebuffer memory, so BAR sizing and platform resource correctness matter. Mode validation accepts only limited bpp handling and does not explicitly reject unsupported bpp values after the known branches, which can leave fields underdefined. PLL calculation avoids 64-bit arithmetic but is sensitive to overflow and frequency bounds. Register tables are hard-coded from scarce documentation; ordering or value changes can break panel/CRT output. Probe manually writes PCI config dword `4`, which is unusual and hardware-specific.

## Test/Build Signals
Build signal is a PCI-capable built-in fbdev configuration with `CONFIG_FB_ASILIANT=y`. Probe success logs `Asiliant 69000 frame buffer` and detected RAM after registration. Runtime checks should cover default 640x480x8 output, 8/16/24 bpp mode setting, RGB555 versus RGB565 pseudo-palette behavior, hardware palette writes, and cleanup through unregister, cmap free, iounmap, memory region release, and framebuffer release.
