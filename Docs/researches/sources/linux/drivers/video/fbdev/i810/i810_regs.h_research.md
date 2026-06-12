# Research: sources/linux/drivers/video/fbdev/i810/i810_regs.h

## Purpose

This header is the register-offset map for the Intel i810/i815 framebuffer driver. It names memory-mapped graphics controller registers, overlay registers, display/cursor registers, and legacy VGA indexed I/O registers used by the i810 source files.

## Important APIs/Data Structures

There are no functions or structs in this file. Its exported data is a set of `#define` constants grouped by hardware block:

- Instruction/interrupt/ring registers such as `IRING`, `INSTDONE`, `IIR`, `PGTBL_ER`, `IPEIR`, and `FW_BLC`.
- Memory and GTT registers such as `DRAMCH`, `MEM_MODE`, and `GTT`.
- PLL/power registers such as `DCLK_2D`, `DCLK_0DS`, and `PWR_CLKC`.
- Overlay registers such as `OVRACT`, `OVOCMD`, `DWINPOS`, and buffer address fields.
- BLT debug/status register offsets.
- display and cursor registers such as `PIXCONF`, `BLTCNTL`, `DPLYBASE`, `CURCNTR`, `CURBASE`, and `CURPOS`.
- VGA sequencer, graphics controller, CRTC, palette, and miscellaneous I/O register indexes.

## Control Flow

This file has no executable control flow. Its structure is a documentation-like map from programmer reference manual offsets to symbolic names consumed by register read/write helpers in the driver.

## Dependencies

The header is standalone apart from include guards. It assumes callers provide the actual I/O accessors, which in this driver are used as `i810_readb/readw/readl` and `i810_writeb/writew/writel` against `par->mmio_start_virtual`.

## Integration Points

`i810_main.c` uses the VGA, PLL, display, cursor, power, and memory-control definitions during mode programming, palette access, blanking, state save/restore, and cursor control. `i810_accel.c` uses ring, parser, display-base, instruction-done, and error-reporting offsets. Timing files reference VGA CRTC register indexes indirectly through encoded register fields.

## Risks

Register constants are a single source of truth; an incorrect offset can cause writes to the wrong hardware block. Some values are byte-addressed VGA I/O aliases while others are memory-mapped offsets, so accessor width and target base matter. The typo-like `BRO1` name for the BLT region is preserved as a constant and could confuse readers expecting `BR01`.

## Test/Build Signals

Build signals are successful inclusion by all i810 objects without duplicate definitions. Runtime signals are indirect: stable mode setting, palette writes, cursor operation, BLT synchronization, and useful error dumps showing valid values from `IIR`, `EIR`, `PGTBL_ER`, `IPEIR`, and `IPEHR`.
