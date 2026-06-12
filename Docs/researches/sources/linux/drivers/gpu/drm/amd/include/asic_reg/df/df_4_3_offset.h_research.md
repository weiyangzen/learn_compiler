# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_4_3_offset.h

## Purpose

This header defines DF 4.3 offsets for the low and high hardware assert mask registers. It provides the address metadata needed to access the assert-mask fields defined in the matching sh/mask header.

## Important APIs/Data Structures

- `_df_4_3_OFFSET_HEADER` is the include guard.
- `regDF_CS_UMC_AON0_HardwareAssertMaskLow` is offset `0x0e3e` with base index `4`.
- `regDF_NCS_PG0_HardwareAssertMaskHigh` is offset `0x0e3f` with base index `4`.
- The exported symbols use the `reg...` prefix, matching the newer generated-register convention in this DF revision.

## Control Flow

There is no runtime flow. The header only defines constants after the include guard permits expansion.

## Dependencies

There are no direct includes. It is designed to pair with `df_4_3_sh_mask.h`, which defines individual hardware assert mask bits for both registers.

## Integration Points

AMDGPU DF 4.3 error handling and diagnostic paths can use these offsets to mask or inspect hardware assert sources. The base index `4` must be supplied to the register access layer that understands indexed register spaces.

## Risks

- These offsets are close consecutive registers, so a wrong base index or revision mix-up can write the wrong mask half.
- The header has address metadata only; code must use the sh/mask header to update individual assert bits safely.
- The names are similar to DF 3.6 hardware assert registers, but the offsets, prefixes, and base index differ.

## Test/Build Signals

Successful AMDGPU compilation confirms macro spelling. Runtime validation should read both low and high hardware assert mask registers through base index `4` and verify that bit-level updates affect the intended low or high mask half.
