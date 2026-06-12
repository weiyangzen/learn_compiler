# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_misc.h

## Purpose

`matroxfb_misc.h` declares shared Matrox helper routines used by the base driver and auxiliary output/DAC modules.

## Important APIs/Data Structures

It exposes PLL calculation, VGA state initialization/restoration, and BIOS PInS reading helpers. `PLL_calcclock()` is an inline wrapper that passes `minfo->features.pll` to `matroxfb_PLL_calcclock()`.

## Control Flow

The only local control flow is the inline wrapper for PLL calculation. All substantive behavior lives in `matroxfb_misc.c`.

## Dependencies

The header depends on `matroxfb_base.h` for `struct matrox_fb_info`, `struct matrox_pll_features`, and `struct my_timming`.

## Integration Points

Chip-specific Matrox code uses this header to avoid duplicating PLL search, VGA register programming, and BIOS-derived board-limit setup. The wrapper gives callers a shorter API when they already have `minfo`.

## Risks

Consumers must pass valid output pointers for PLL divisor results and must account for `matroxfb_vgaHWinit()` mutating timing values. The header itself does not guard against missing helper objects; build configuration must link the implementation.

## Test/Build Signals

Build signals are successful inclusion by Matrox base, DAC, and output modules. Runtime signals are indirect: modes should get valid PLL divisors, VGA state should restore cleanly, and board limits should be read before mode validation.
