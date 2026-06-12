# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_pixpll.c

## Purpose
Implements per-pipe Loongson pixel PLL setup, parameter lookup/compute, hardware programming, lock waiting, rate reporting, and managed cleanup.

## Important APIs/Data Structures
Key API is `lsdc_pixpll_init()`. Important internal data includes `struct lsdc_pixpll_reg`, `union lsdc_pixpll_reg_bitmap`, and the `pixpll_parms_table` of known mode clocks. Operation table `__pixpll_default_funcs` supplies setup, compute, update, get_rate, and print.

## Control Flow
Setup ioremaps the PLL register and allocates private parameters. Atomic CRTC check calls compute: it first searches the lookup table by pixel clock, otherwise brute-forces div_out/div_ref/loopc within constraints for less than 1000 kHz error. Update bypasses and disables the PLL, powers down, toggles parameter load, writes parameters, powers up, waits for lock, enables output, and unbypasses.

## Dependencies
Depends on DRM managed/printer APIs, delay helpers, central driver state, chip descriptor PLL register offsets, and MMIO read/write helpers.

## Integration Points
Initialized per CRTC in `lsdc_crtc.c`; CRTC atomic check stores computed params in private CRTC state, and mode set writes them to hardware. Debugfs CRTC clock output calls `get_rate()` and `print()`.

## Risks
The lookup table matches only by clock, not resolution/refresh despite storing those fields. Computation returns the min error when not acceptable, but callers treat nonzero as failure. Bitfield layout assumes register packing and endian behavior. Lock wait only logs loop count and does not fail update.

## Test/Build Signals
Build signal is CRTC pixel PLL init compiling. Runtime signals include successful mode validation, modeset without PLL errors, debugfs showing actual output frequency close to requested pixel clock.
