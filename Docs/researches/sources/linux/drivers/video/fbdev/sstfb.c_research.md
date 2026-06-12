# Research: sources/linux/drivers/video/fbdev/sstfb.c

## Purpose
`sstfb.c` implements a PCI fbdev driver for 3dfx Voodoo Graphics and Voodoo2 boards. It initializes FBI registers and RAMDAC clocks, maps the Voodoo linear framebuffer, validates 16 bpp display modes against chip timing limits, exposes VGA pass-through control, and registers a packed-pixel truecolor framebuffer.

## Important APIs/Data Structures
The driver uses module parameters `mem`, `vgapass`, `clipping`, `gfxclk`, `slowpci`, and `mode_option`. `voodoo_spec[]` describes per-chip default and maximum graphics clocks. Hardware access is wrapped by register/DAC helpers such as `sst_read()`, `sst_write()`, `sst_dac_read()`, and indexed DAC accessors. `struct pll_timing`, `struct dac_switch`, `struct sst_spec`, and `struct sstfb_par` come from `<video/sstfb.h>` and carry PLL settings, DAC operations, chip type, mapped MMIO, palette, timing fields, and PCI device state. `sstfb_ops` provides IOMEM fbdev defaults plus check_var, set_par, setcolreg, and ioctl.

## Control Flow
`sstfb_init()` parses `video=sstfb:` options and registers the PCI driver. Probe removes conflicting apertures, enables PCI, allocates `fb_info`, records chip type, reserves/remaps the 4 MiB MMIO region and 4 MiB framebuffer window, initializes hardware through `sst_init()`, detects framebuffer memory size, selects an initial mode via `fb_find_mode()`, validates it, programs hardware with `sstfb_set_par()`, allocates cmap, registers the framebuffer, clears the screen, and optionally creates a `vgapass` sysfs file. `sst_init()` resets the FBI/video/FIFO blocks, disables DRAM refresh, remaps DAC access, detects RAMDAC type, programs graphics clock, restores FBI defaults, and reenables clock/FIFO access. Remove reverses sysfs, shutdown, mappings, regions, cmap, registration, and allocation.

## Dependencies
The driver depends on PCI, aperture conflict removal, fbdev IOMEM defaults, low-level MMIO and PCI config-space register programming, Voodoo register definitions in `<video/sstfb.h>`, user-copy APIs for custom ioctls, and optional `CONFIG_FB_DEVICE` sysfs support. Mode validation uses fbdev timing fields and clock conversion macros. RAMDAC support is table-driven for TI TVP3409, AT&T ATT20C409, and ICS5342.

## Integration Points
The fbdev core sees a single truecolor framebuffer with pseudo-palette entries stored in `sstfb_par::palette`. Users can set initial mode and hardware options through module parameters or boot options. VGA pass-through is controlled by both custom ioctls `SSTFB_SET_VGAPASS`/`SSTFB_GET_VGAPASS` and the optional `/sys/class/graphics/fbX/vgapass` attribute. PCI IDs bind 3dfx Voodoo and Voodoo2 devices, with driver data selecting timing limits and clock defaults.

## Risks
Only 16 bpp modes are supported; comments mention removed or unfinished 24/32 bpp paths. `__sst_wait_idle()` busy-waits indefinitely until five idle reads, so a wedged board can hang the CPU. Memory-size probing writes patterns into framebuffer memory and assumes up to 4 MiB, while comments note 4 MiB banked-memory concerns. Forced `gfxclk` can be dangerous despite range checks. The source in this tree contains duplicated lines in `sstfb_check_var()` and `sst_shutdown()`, which are build-review risks. Several failure comments acknowledge hardware may not be returned to a safe state if initialization fails midway.

## Test/Build Signals
Build signal is successful compilation with fbdev PCI support and `<video/sstfb.h>` definitions. Probe-time signals include successful MMIO/framebuffer reservations and mappings, recognized DAC type, memory-size detection or accepted `mem=` override, valid initial mode, cmap allocation, and framebuffer registration. Runtime signals include stable 16 bpp output, correct PLL-derived pixel clock, working clipping/no-clipping behavior, VGA pass-through ioctl/sysfs changes, clean screen clear, and remove/shutdown leaving VGA pass-through and clocks in the expected state.
