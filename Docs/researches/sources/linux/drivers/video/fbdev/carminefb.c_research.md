# Research: sources/linux/drivers/video/fbdev/carminefb.c

## Purpose
`carminefb.c` is a PCI fbdev driver for Fujitsu Carmine graphics devices. It initializes Carmine display/DRAM hardware and exposes one or two 32-bit truecolor framebuffer devices backed by separate regions of the card's memory BAR.

## Important APIs/Data Structures
`struct carmine_hw` stores the mapped register BAR, mapped screen memory, and up to two `fb_info` pointers. `struct carmine_fb` stores per-display register base, screen offset, current/new mode indexes, selected timing descriptor, and pseudo-palette. `struct carmine_resolution` describes mode timing values for the supported 640x480 and 800x600 modes.

Key functions include mode validation (`carmine_find_mode()`, `carmine_check_var()`), palette setup (`carmine_setcolreg()`), display register initialization (`carmine_init_display_param()`, `set_display_parameters()`), DRAM/device initialization (`init_hardware()`), framebuffer allocation (`alloc_carmine_fb()`), and PCI probe/remove/init.

## Control Flow
Module init rejects disabled modesetting or a zero display mask, then registers the PCI driver. Probe removes conflicting apertures, enables PCI, allocates `carmine_hw`, reserves and maps the config BAR and framebuffer BAR, limits/remaps display memory to the two-display requirement, initializes hardware registers and DRAM, then allocates display 0 and/or display 1 framebuffers according to `fb_displays`. Each framebuffer uses `fb_find_mode()`, registers with fbdev, and programs display registers on `fb_set_par()`.

## Dependencies
The driver depends on PCI, aperture conflict handling, fbdev IOMEM ops, MMIO accessors, module parameters, and timing constants from `carminefb.h` and `carminefb_regs.h`. Build-time DRAM defaults depend on one of the configuration blocks in `carminefb.h` supplying the `CARMINE_DFLT_*` macros.

## Integration Points
Users configure initial mode using `fb_mode` or `fb_mode_str`, and select active displays with `fb_displays`. The PCI ID table matches Fujitsu vendor `0x10cf`, device `0x202b`. Userspace integrates through standard truecolor fbdev access to each registered `/dev/fb*`.

## Risks
Supported modes are intentionally narrow: only 640x480 and 800x600 at 32 bpp. DRAM timing macros are compile-time board assumptions and can be wrong for custom hardware. `carminefb_fix` is static and reused while probing displays, so shared fix fields must remain consistent. Endianness-specific color offsets and the big-endian pseudo-palette write are hardware-sensitive. The DRAM initialization wait can fail after a long polling loop.

## Test/Build Signals
Build signals include missing `CARMINE_DFLT_*` macros if no supported DRAM configuration is enabled. Runtime tests should cover PCI probe/removal, BAR reservation failures, both display masks, both modes, invalid mode rejection, colormap writes to the pseudo-palette, and hardware init timeout behavior.
