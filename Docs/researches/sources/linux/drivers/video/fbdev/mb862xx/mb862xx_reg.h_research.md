# Research: sources/linux/drivers/video/fbdev/mb862xx/mb862xx_reg.h

## Purpose
This header defines register offsets, base addresses, bit masks, and board constants for Fujitsu MB862xx graphics controllers.

## Important APIs/Data Structures
Key definitions cover MMIO layout, host/PIO registers, display controller registers, layer/cursor/palette bits, I2C registers, capture registers, Carmine-specific register bases, interrupt masks, DRAM controller registers, and reference clocks.

## Control Flow
There is no executable flow. The constants are consumed by register programming code in the core, acceleration, and I2C files.

## Dependencies
It is included by MB862xx source files that provide the `inreg()` and `outreg()` access macros via `mb862xxfb.h`.

## Integration Points
The driver's probe code uses base offsets to derive relocatable register blocks. Mode-setting, capture ioctl handling, acceleration, interrupts, and I2C all rely on these names for consistent hardware access.

## Risks
Incorrect offsets or masks can corrupt unrelated hardware state. Several constants are specific to Coral-P, Lime, or Carmine, so using them with the wrong `par->type` is hazardous.

## Test/Build Signals
Signals are compile success across Lime and PCI-GDC configurations, plus runtime register dumps through the driver's `dispregs` sysfs attribute matching expected hardware values.
