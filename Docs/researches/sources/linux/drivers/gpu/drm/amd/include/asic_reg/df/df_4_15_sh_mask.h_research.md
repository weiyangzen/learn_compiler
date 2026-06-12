# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_4_15_sh_mask.h

## Purpose

This header defines the DF 4.15 bit layout for the `DisIntAtomicsLclProcessing` field in `NCSConfigurationRegister1`. It is the field companion to the single-register DF 4.15 offset header in this group.

## Important APIs/Data Structures

- `_df_4_15_SH_MASK_HEADER` is the include guard.
- `NCSConfigurationRegister1__DisIntAtomicsLclProcessing__SHIFT` is `0x3`.
- `NCSConfigurationRegister1__DisIntAtomicsLclProcessing_MASK` is `0x0003FFF8L`.
- No functions, structs, or enums are defined.

## Control Flow

There is no executable behavior. Consumers use the shift and mask constants in their own field extraction or update sequences.

## Dependencies

There are no direct includes. Correct usage depends on `df_4_15_offset.h` for the `regNCSConfigurationRegister1` offset and base index.

## Integration Points

The field likely integrates with DF/NCS configuration paths that enable or disable local processing of internal atomics. The wide mask starting at bit 3 suggests a multi-bit field rather than a single boolean, so callers should treat it as an encoded value.

## Risks

- The field name starts with `Dis`, so value polarity may be easy to misread in caller logic.
- The mask spans bits 3 through 17. Treating it as a one-bit flag would corrupt or ignore most of the field.
- Writes must preserve bits outside `0x0003FFF8L` in `NCSConfigurationRegister1`.

## Test/Build Signals

Preprocessor inclusion validates the macro names. Runtime validation should use read/modify/write checks on `NCSConfigurationRegister1`, confirming that only the masked bits change and that atomic-processing behavior matches the programmed field value.
