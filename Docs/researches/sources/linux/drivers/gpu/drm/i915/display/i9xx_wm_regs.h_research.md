# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_wm_regs.h

## Purpose

`i9xx_wm_regs.h` centralizes legacy watermark, FIFO arbitration, drain latency, and Ironlake low-power watermark register definitions used by `i9xx_wm.c`.

## Important APIs and data structures

- FIFO arbitration registers: `DSPARB()`, `DSPARB2`, and `DSPARB3`, with masks/shifts for pipe and sprite FIFO start positions.
- Watermark registers: `DSPFW1()`, `DSPFW2()`, `DSPFW3()`, VLV/CHV `DSPFW4` through `DSPFW9_CHV`, and high-bit registers `DSPHOWM` and `DSPHOWM1`.
- Drain latency register helper: `VLV_DDL(pipe)` plus cursor/sprite/plane shifts, precision bits, and `DRAIN_LATENCY_MASK`.
- FIFO sizing constants: platform FIFO sizes, cacheline sizes, max watermark values, Pineview defaults/guards, and cursor FIFO limits.
- ILK-era registers: `WM0_PIPE_ILK(pipe)`, `WM1_LP_ILK`, `WM2_LP_ILK`, `WM3_LP_ILK`, `WM*S_LP_*`, `WM_MISC`, and `WM_DBG`.

## Control flow

This file has no executable control flow. It provides preprocessor macros that encode register offsets and bitfield helpers. `i9xx_wm.c` composes these macros into MMIO reads/writes for computing, reading, and programming hardware watermarks.

## Dependencies

The file includes `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_BASE_PIPE3`, `_MMIO_PORT`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`.

## Integration points

All register names here are consumed by the legacy watermark implementation. They also express platform-specific layout differences such as VLV/CHV extra high bits and ILK/BDW FBC field width differences.

## Risks

- A wrong mask or shift would silently corrupt adjacent register fields and could cause display underruns or broken FIFO partitioning.
- Some VLV/CHV register aliases have unusual addresses and comments, so cleanup or deduplication must be done carefully.
- FIFO size constants are part of hardware contract assumptions used in validation; changing them affects watermark validity decisions.

## Test/build signals

- Compile-time coverage verifies macro syntax and register helper compatibility.
- Runtime coverage is indirect: successful watermark programming, correct VLV FIFO readout, absence of underrun warnings, and no `drm_WARN_ON()` from watermark validation paths.
