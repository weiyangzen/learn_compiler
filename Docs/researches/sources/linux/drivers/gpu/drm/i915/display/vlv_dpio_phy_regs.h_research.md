# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_dpio_phy_regs.h

## Purpose
`vlv_dpio_phy_regs.h` names the Valleyview and Cherryview DPIO PHY register offsets and bit fields used by display PHY programming. It is a register contract header rather than executable logic: callers combine the offset macros with IOSF sideband DPIO accessors to program PLL, common-lane, PCS, and TX-lane state.

## Important APIs/Data Structures
- `_VLV_CMN()`, `_CHV_CMN()`, `_VLV_PLL()`, `_CHV_PLL()`, `_VLV_REF()`, `_VLV_PCS*()`, and `_VLV_TX*()` encode the DPIO register address layout.
- `VLV_PLL_DW*`, `CHV_PLL_DW*`, `VLV_PCS*`, `VLV_TX*`, `CHV_CMN*`, and `CHV_TX*` provide typed names for hardware doublewords.
- Bit helpers such as `DPIO_S1_DIV()`, `DPIO_M2_DIV()`, `DPIO_CHV_P1_DIV()`, `DPIO_SWING_MARGIN000()`, and `DPIO_FRC_LATENCY()` use `REG_FIELD_PREP()`/`REG_GENMASK()` to keep field construction consistent.

## Control Flow
There is no runtime control flow. The file establishes address and mask constants that other display PHY code uses during modeset, PLL bring-up, lane reset, swing/de-emphasis programming, and Cherryview power-management programming.

## Dependencies
- Includes `intel_display_reg_defs.h` for `_PIPE()`, `REG_BIT()`, `REG_GENMASK()`, and `REG_FIELD_PREP()`.
- Depends on the `enum dpio_channel`/pipe-style values used by callers to select `ch`, `cl`, `lane`, and `dw`.

## Integration Points
- Used with `vlv_dpio_read()`/`vlv_dpio_write()` from `vlv_sideband.*`.
- Supports older Valleyview/Cherryview display PHY users such as DP/HDMI/DPIO PLL code outside this work item.
- Complements `vlv_iosf_sb` sideband plumbing: the macros define register numbers, while sideband code selects the IOSF unit.

## Risks
- Register macros encode chipset-specific address maps; a wrong channel/lane parameter silently targets unrelated PHY state.
- Some names preserve historical quirks, for example `DPIO_SWING_DEEMPH6P0_SHIFT` is shaped like a field-prep macro despite the `_SHIFT` suffix.
- Because this file has no type-safe wrapper layer, caller-side platform checks are the main protection against applying VLV fields to CHV-only registers or vice versa.

## Test/Build Signals
- Compile coverage comes from display driver objects that include this header.
- Runtime validation is indirect: failures appear as PLL lock failures, link training/display bring-up failures, or warnings from sideband reads.
- Useful checks are i915 display modeset tests on Valleyview/Cherryview hardware and build coverage with `CONFIG_DRM_I915`.
