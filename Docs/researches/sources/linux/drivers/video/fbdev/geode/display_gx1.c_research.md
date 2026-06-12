# Research: sources/linux/drivers/video/fbdev/geode/display_gx1.c

## Purpose
`display_gx1.c` implements the Geode GX1 display-controller operations. It reads chipset configuration registers, determines framebuffer size from memory-controller state, programs display mode timing and output registers, and exposes GX1 palette programming through `gx1_dc_ops`.

## Important APIs/Data Structures
`gx1_gx_base()` returns the GX1 graphics base address from configuration register `CONFIG_GCR`. `gx1_frame_buffer_size()` maps memory-controller registers to compute framebuffer size. `gx1_set_mode()` and `gx1_set_hw_palette_reg()` are assigned into `const struct geode_dc_ops gx1_dc_ops`.

The file uses `struct geodefb_par` from `geodefb.h`, including `dc_regs` and `vid_ops`.

## Control Flow
`gx1_read_conf_reg()` serializes access to index/data configuration ports 0x22/0x23 with a spinlock, temporarily enables configuration mapping through CCR3, reads the requested register, and restores CCR3.

`gx1_frame_buffer_size()` maps the memory-controller block relative to `gx1_gx_base()`, sums detected DIMM sizes from `MC_BANK_CFG`, reads graphics base from `MC_GBASE_ADD`, unmaps registers, and returns DRAM size minus framebuffer base.

`gx1_set_mode()` unlocks display-controller registers, blanks and disables timing, disables FIFO/compression, clears and sets DCLK state through video ops, writes framebuffer offset, line delta, buffer size, output format, timing registers, final output/timing/general config, calls `configure_display()`, and relocks. Palette programming writes RGB666-formatted values.

## Dependencies
The file depends on `geodefb.h`, `display_gx1.h`, fbdev, raw I/O port access, MMIO accessors, delays, and board-specific video operations for DCLK and output configuration.

## Integration Points
The GX1 core links this object into `gx1fb.o`. The core calls `gx1_dc_ops` for mode setting and palette writes, while video operations from CS5530 support provide clock and display routing.

## Risks
Configuration-port access is global and must remain locked to avoid races. Framebuffer-size calculation assumes memory-controller register layout and can return negative error from a function otherwise used as a size. Timing setup contains FIXME comments for DCLK division and pixel/line doubling, indicating incomplete coverage for some modes.

## Test/Build Signals
Build validation requires `CONFIG_FB_GEODE_GX1` and matching core/video objects. Runtime signals include correct GX base, framebuffer-size detection, stable mode changes, correct flat-panel/CRT output through video ops, and correct 6-bit palette color scaling.
