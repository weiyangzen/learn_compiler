# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_ui_scaler.c

## Purpose
This file programs the graphics scaler unit used by Allwinner UI layers on DE2/DE3 hardware.

## Important APIs/Data Structures
Public functions are `sun8i_ui_scaler_enable()` and `sun8i_ui_scaler_setup()`. The file contains `lan2coefftab16`, a 16-entry-per-scale coefficient table from the vendor BSP. Internal helpers compute the scaler unit base address and the coefficient-table index for a fixed-point scale step.

## Control Flow
`sun8i_ui_scaler_base()` derives the register base from hardware generation, VI scaler count, and layer channel. `sun8i_ui_scaler_setup()` converts DRM 16.16 phase and scale values to the scaler's 20-bit fractional representation, writes input/output sizes, steps, phases, selects coefficients from `lan2coefftab16`, and writes horizontal coefficients. `sun8i_ui_scaler_enable()` writes the control register with enable and coefficient-ready bits or clears it.

## Dependencies
It depends on `sun8i_ui_scaler.h` for register offsets and scale constants, `sun8i_vi_scaler.h` for VI scaler base constants, and mixer layer configuration fields such as `de_type`, `vi_scaler_num`, and `channel`.

## Integration Points
`sun8i_ui_layer_update_coord()` calls this setup when a UI layer needs scaling or fractional positioning on non-DE33 hardware. The scaler shares address space with VI scaler units, so base computation must coordinate with mixer configuration.

## Risks
Coefficient index selection compresses many scale ratios into a small table; off-by-one errors can degrade quality or access outside the table. The code writes only horizontal coefficients, matching the hardware path used here, so assumptions about vertical coefficient programming should not be changed casually. Base-address math depends on accurate `vi_scaler_num`.

## Test/Build Signals
Build coverage requires the scaler and mixer headers to agree on constants. Runtime validation should include upscaling/downscaling, fractional source offsets, multiple channels, DE2 versus DE3 base calculations, and disabling scaling when not needed.
