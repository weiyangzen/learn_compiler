# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_4_3_sh_mask.h

## Purpose

This header defines per-bit shift and mask constants for the DF 4.3 hardware assert mask registers. It covers 32 low assert mask bits and 32 high assert mask bits.

## Important APIs/Data Structures

- `_df_4_3_SH_MASK_HEADER` is the include guard.
- `DF_CS_UMC_AON0_HardwareAssertMaskLow__HWAssertMsk0..31__SHIFT` and matching `_MASK` macros map low assert bits to positions 0 through 31.
- `DF_NCS_PG0_HardwareAssertMaskHigh__HWAssertMsk0..31__SHIFT` and matching `_MASK` macros map high assert bits to positions 0 through 31.
- The masks are single-bit `0x00000001L` through `0x80000000L` values for each 32-bit register.

## Control Flow

There is no runtime control flow. The file is a generated constant table used by downstream read/modify/write code.

## Dependencies

The header has no direct includes. It depends conceptually on `df_4_3_offset.h` to locate `regDF_CS_UMC_AON0_HardwareAssertMaskLow` and `regDF_NCS_PG0_HardwareAssertMaskHigh`.

## Integration Points

The macros integrate with DF 4.3 error reporting, hardware assert suppression, and diagnostic controls. They let code address individual assert lines without open-coded bit constants.

## Risks

- There are 64 near-identical field definitions; manual use can easily pick the high register when the low one is intended, or vice versa.
- The bit numbering restarts at zero in the high register. Code that models the pair as a 64-bit value must translate bit 32 to high-register bit 0.
- Whole-register writes can mask or unmask multiple asserts unintentionally; read/modify/write operations should use the specific mask constants.

## Test/Build Signals

Build validation is basic macro availability. Runtime confidence comes from targeted register tests that toggle selected low and high assert mask bits, verify no adjacent bits change, and confirm error-reporting behavior follows the mask state.
