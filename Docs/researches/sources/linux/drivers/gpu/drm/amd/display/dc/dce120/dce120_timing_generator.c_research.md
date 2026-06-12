# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c

## Purpose
This file implements the DCE12/SOC15 timing-generator variant. It mirrors much of the DCE110 CRTC behavior while using SOC15 register access helpers and DCE12 register names, adding DCE12 timing limits and CRC/test-pattern support.

## Important APIs and Data Structures
- Exports `dce120_timing_generator_construct()`.
- Defines SOC15 register helper macros such as `CRTC_REG_UPDATE_N`, `CRTC_REG_SET_N`, and one-to-five-field wrappers.
- Installs `dce120_tg_funcs` as the timing-generator vtable.
- Uses `struct dce110_timing_generator` as the common object storage and `struct dce110_timing_generator_offsets` for SOC15 offset selection.
- Consumes timing, DRR, GSL, CRC, test-pattern, and color structures from the shared timing-generator API.

## Control Flow
Validation first delegates to DCE110 validation, then enforces DCE12-specific minimum vertical blank and sync widths. Enable clears master update mode and underflow update lock before calling BIOS enable. Direct programming writes blanking totals and vtotal min/max via SOC15 helpers. Vblank waits and scanout queries read SOC15 status registers through the stored CRTC offset.

GSL setup/teardown programs DCP GSL and CRTC GSL registers. Reset-trigger setup derives trigger polarity from VSYNC polarity, uses GSL group 0 as the trigger source, and arms force-count-now mode. DRR programming updates vtotal min/max/control and static-screen masks. Test-pattern programming supports color squares, bars, ramp, and video mode. CRC programming supports engines 0 and 1 with window controls and data readback.

## Dependencies
- DCE12 SOC15 register offset and mask headers plus `soc15_hw_ip.h` and `vega10_ip_offset.h`.
- Shared DCE110 timing-generator validation and helpers.
- BIOS CRTC enable/programming hooks and generic SOC15 register helpers.

## Integration Points
- Added to the DCE120 build by the local Makefile.
- Higher-level DC code uses it through the generic `timing_generator_funcs` table.
- Reuses DCE110 disable, counter movement, and two-pixels-per-container helpers while overriding DCE12 register programming.

## Risks
- The visible macros `CRTC_REG_UPDATE_4` and `CRTC_REG_UPDATE_5` pass `3` as the field count despite accepting four/five fields, which is a serious register-programming risk if present in compiled source.
- The visible source contains duplicated return/switch/timing-control tokens.
- SOC15 register helper misuse can silently write wrong offsets or partial fields.
- Some callbacks are marked "never be called" but still installed, so unexpected callers may exercise less-tested paths.

## Test and Build Signals
- Build signal is successful compilation through `dce120/Makefile` and linkage with DCE110 helpers.
- Runtime validation should cover mode set with direct and VBIOS timing paths, vblank waits, DRR, GSL, reset trigger, test patterns for each depth/mode, vertical interrupt programming, and CRC configure/read.
- No tests were run for this research pass.
