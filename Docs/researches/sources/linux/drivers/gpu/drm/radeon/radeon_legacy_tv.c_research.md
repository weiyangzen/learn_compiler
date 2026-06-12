# Research: sources/linux/drivers/gpu/drm/radeon/radeon_legacy_tv.c

## Purpose
This file contains the legacy TV encoder programming tables and register computations for analog TV output. It selects NTSC/PAL-like TV standards, writes timing tables through the TV FIFO, computes restarts and PLL adjustments, and tweaks CRTC timing for TV modes.

## Important APIs/data structures
- `struct radeon_tv_mode_constants` describes per-TV-standard timing constants, PLL values, restart defaults, and horizontal/vertical code tables.
- `available_tv_modes[]` stores the supported standards.
- `radeon_legacy_tv_mode_set()` programs TV timing, filtering, restart, DAC, and master-control registers.
- `radeon_legacy_tv_adjust_crtc_reg()`, `radeon_legacy_tv_adjust_pll1()`, and `radeon_legacy_tv_adjust_pll2()` modify CRTC/PLL values before legacy CRTC programming writes them.
- Internal helpers include TV mode lookup, PLL lock polling, FIFO read/write, timing-table restore, and restart initialization.

## Control flow
Mode set chooses constants from the encoder's `tv_std`, writes/updates TV timing tables, calculates restarts from mode geometry and user positioning/size fields, programs horizontal/vertical/frestart values, sets TV filters and sync/timing control, waits for PLL lock where needed, and enables TV master state. CRTC adjustment functions rewrite totals and sync starts to the TV standard's expected scan timing. PLL adjustment functions replace computed pixel-clock dividers with TV constants and source selections.

## Dependencies
The file depends on Radeon encoder private TV DAC state from `radeon_mode.h`, legacy CRTC calls, register macros, DRM display modes, and the low-level MMIO/PLL accessors. It is used from `radeon_legacy_encoders.c` and `radeon_legacy_crtc.c`.

## Integration points
When a TV DAC encoder is active, encoder mode_set calls `radeon_legacy_tv_mode_set()`. Legacy CRTC timing and PLL setup call the adjustment helpers before writing final register values. User-facing TV standard and sizing/position properties are stored in `struct radeon_encoder_tv_dac` and consumed here.

## Risks
The TV code is table-driven and sensitive to off-by-one timing fields. FIFO access requires correct address/data sequencing and polling. PLL constants differ for 27 MHz and 14 MHz references and must match selected TV standards. TV positioning and sizing adjustments can produce invalid timing if bounds are not maintained.

## Test/build signals
Runtime signals are successful composite/S-video modes for NTSC/PAL variants, stable TV PLL lock, correct image position/size property effects, and absence of TV FIFO or blank output regressions. Build coverage requires legacy TV symbols referenced by both CRTC and encoder code.
