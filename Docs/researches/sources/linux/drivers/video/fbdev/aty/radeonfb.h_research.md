# Research: sources/linux/drivers/video/fbdev/aty/radeonfb.h

## Purpose

`radeonfb.h` is the shared private interface for the Radeon fbdev driver. It defines chip families, feature flags, errata, monitor/DDC/connector enums, PLL and panel data, complete mode register snapshots, private driver state, MMIO/PLL/BIOS access macros, inline utilities, and cross-file function prototypes.

## Important APIs and Data Structures

- `enum radeon_family` names supported chip families from original Radeon through R420/RS480-era hardware.
- `enum radeon_chip_flags` packs chip family and flags into PCI table `driver_data`, including mobility, IGP, and second CRTC support.
- `enum radeon_errata` controls PLL dummy-read, PLL-delay, and R300 clock-gating workarounds.
- `enum radeon_montype`, `enum ddc_type`, and `enum conn_type` describe monitor type, DDC port, and connector type.
- `struct pll_info` stores pixel PLL limits plus memory/system/reference clocks and reference divider.
- `struct radeon_regs` is the central saved/programmed register image for common registers, CRTC1/CRTC2, flat panel, PLL/PPLL2, surface registers, palette validity, and computed PLL dividers.
- `struct panel_info` stores native flat-panel timing, power delay, and optional BIOS-provided PLL divider values.
- `struct radeon_i2c_chan` is present under `CONFIG_FB_RADEON_I2C` and carries adapter/algo data for DDC busses.
- `struct radeonfb_info` is the per-device private state tying together `fb_info`, PCI/OF references, MMIO/framebuffer mappings, BIOS pointer, chip attributes, monitor/EDID/mode data, PLL data, PM state, timers, locks, and optional I2C channels.

## Control Flow

The header itself has no runtime flow, but it structures cross-file behavior. `radeon_base.c` allocates and populates `struct radeonfb_info`, uses the register and PLL macros to program hardware, and calls prototypes declared here. `radeon_monitor.c` fills monitor and panel fields. `radeon_i2c.c` fills `rinfo->i2c[]` and returns EDID through monitor fields. `radeon_pm.c` uses PM fields, `save_regs`, and mode state for suspend/resume. Acceleration and backlight files use the same private state and exported helper prototypes.

Inline helpers define repeated policy: `round_div()` for clock math, `var_to_depth()` for 15/16 bpp distinction, and `radeon_get_dstbpp()` for mapping fbdev depth to Radeon destination bpp encodings. PLL errata inline wrappers call slow paths only when `rinfo->errata` requires them.

## Dependencies

The header pulls in Linux module/kernel/scheduler/delay/PCI/fbdev headers, optional I2C headers, architecture I/O, optional SPARC PROM support, and `<video/radeon.h>` hardware definitions. It assumes source files using MMIO macros have a local variable named `rinfo`, because `INREG`, `OUTREG`, `INPLL`, and related macros expand against that identifier.

## Integration Points

- Private ABI among `radeon_base.c`, `radeon_i2c.c`, `radeon_monitor.c`, `radeon_pm.c`, acceleration code, and backlight code.
- Hardware register access facade through `INREG*`, `OUTREG*`, `OUTREGP`, BIOS byte/word/dword macros, and PLL helper macros.
- fbdev integration through `struct fb_info`, `struct fb_var_screeninfo`, colormap/pseudo-palette fields, monitor modelists, and fb operation prototypes.
- PCI/firmware integration through `struct pci_dev`, optional `struct device_node`, and BIOS image access fields.
- PM integration through `enum radeon_pm_mode`, `save_regs`, `asleep`, `lock_blank`, `dynclk`, `no_schedule`, and `reinit_func`.

## Risks

- Macros depend on a visible `rinfo` variable, which reduces type/locality safety and can make refactors fragile.
- `struct radeon_regs` mirrors many hardware registers but comments warn that some chip settings may be tweaked without being represented.
- `save_regs[100]` is an untyped array in `struct radeonfb_info`; its index contract is defined only by PM implementation.
- Conditional fields under `CONFIG_FB_RADEON_I2C` and architecture options mean structure layout and available prototypes vary with Kconfig.
- `CHIP_FAMILY_UNKNOW` appears misspelled but is part of the enum and should not be casually renamed without checking users.
- PLL locking comments state that PLL register index access intentionally lacks a spinlock and relies on task context/console locking, so new callers must respect that contract.

## Test and Build Signals

- Header changes should be compile-tested across I2C enabled/disabled, PM enabled/disabled, PPC/SPARC/x86, and backlight enabled/disabled configurations.
- API consistency signals include successful builds of base, monitor, I2C, PM, acceleration, and backlight translation units.
- Runtime signals are indirect: correct chip-family classification, mode programming, EDID probing, dynamic PM, and acceleration all depend on this header’s shared structures and macros matching implementation expectations.
