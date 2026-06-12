# Research: sources/linux/drivers/video/fbdev/i810/i810_main.c

## Purpose

This is the main Intel i810/i815 framebuffer driver. It owns PCI probing, resource mapping, AGP-backed framebuffer allocation, mode validation and programming, palette handling, hardware cursor support, power management, module parameters, and fbdev operation registration.

## Important APIs/Data Structures

- `i810fb_driver` and `i810fb_pci_tbl` bind supported Intel 810/815 PCI IDs.
- `i810fb_ops` exposes fbdev operations including check/set mode, colormap, blanking, panning, accelerated drawing, cursor, mmap, and sync.
- Per-device state is held in `struct i810fb_par`, including MMIO/aperture mappings, AGP memory, register snapshots, cursor heap, pseudo palette, monitor data, and flags.
- Module/options state includes `vram`, `voffset`, `bpp`, `xres`, `yres`, `vyres`, `accel`, `mtrr`, `sync`, `extvga`, `dcolor`, and `ddc3`.

## Control Flow

Probe begins in `i810fb_init_pci()`: conflicting apertures are removed, `fb_info` and pixmap storage are allocated, PCI BARs are enabled/mapped, defaults are initialized, AGP framebuffer/ring/cursor memory is allocated and bound, hardware defaults are applied, EDID or configured initial modes are resolved, `fb_check_var()` validates the mode, the ring buffer is initialized, and `register_framebuffer()` publishes the device.

Mode setting flows through `i810fb_check_var()` and `i810fb_set_par()`. `check_var` normalizes bpp/resolution, enforces DVT constraints when applicable, validates memory and monitor limits, fills timings, and assigns RGB bitfields. `set_par` decodes `var` into register fields, programs PLL/VGA/extended VGA/2D/color/pitch registers, initializes the cursor, and updates fixed info and acceleration flags.

Open/release save and restore VGA state around first/last users. Suspend blanks the display, syncs acceleration, unbinds AGP allocations, saves PCI state, and powers down. Resume restores PCI state, rebinds AGP memory, reprograms the mode, and unblanks.

## Dependencies

The file includes PCI, fbdev, aperture, AGP, console, I/O, and VGA-state infrastructure. It depends on register definitions in `i810_regs.h`, private state and constants in `i810.h`, and helper prototypes from `i810_main.h`. Optional I2C/DDC integration is controlled by `CONFIG_FB_I810_I2C`.

## Integration Points

It integrates the timing implementation from either `i810_dvt.c` or `i810_gtf.c`, acceleration from `i810_accel.c`, optional I2C EDID probing, fbdev modelist helpers, AGP backend allocation, and architecture write-combining via `arch_phys_wc_add()`.

## Risks

The driver directly sequences VGA, PLL, DRAM refresh, and display registers; incorrect order can blank or corrupt output. AGP allocation and binding errors must be unwound carefully. Cursor image handling allocates atomic memory and writes a fixed 64x64 hardware format. Resource cleanup must avoid leaving write-combining or memory regions active after probe failures.

## Test/Build Signals

Build signals include successful compilation under `CONFIG_FB_I810`, with optional I2C and GTF/DVT variants. Runtime signals include probe logs naming the chipset, VRAM, monitor range, and selected mode; successful `/dev/fb` registration; stable suspend/resume; working panning/cursor/palette updates; and clean removal without leaked regions or AGP allocations.
