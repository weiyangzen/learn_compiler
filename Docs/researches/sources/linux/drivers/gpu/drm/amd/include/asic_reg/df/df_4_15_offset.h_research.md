# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/df/df_4_15_offset.h

## Purpose

This header defines the DF 4.15 offset for `NCSConfigurationRegister1`. It is a narrow register map fragment for a newer Data Fabric revision.

## Important APIs/Data Structures

- `_df_4_15_OFFSET_HEADER` is the include guard.
- `regNCSConfigurationRegister1` is defined as offset `0x0901`.
- `regNCSConfigurationRegister1_BASE_IDX` is defined as `4`.
- The header uses the `reg...` naming convention rather than the older `mm...` prefix used in some DF 1.7 and 3.6 headers.

## Control Flow

There is no runtime control flow. The preprocessor guard controls whether the single register offset pair is emitted.

## Dependencies

The file has no direct includes. It is meant to pair with `df_4_15_sh_mask.h`, which defines the `DisIntAtomicsLclProcessing` field within `NCSConfigurationRegister1`.

## Integration Points

AMDGPU code for DF 4.15 can use this offset and base index to access NCS configuration state. The base index `4` is an important integration detail for register helpers that select an indexed register aperture.

## Risks

- Only one register is defined, so consumers must include other revision headers for broader DF 4.15 register coverage.
- The `reg...` prefix and base index `4` differ from older DF headers in this group; copying access patterns from `mm...` headers can select the wrong accessor or base.
- A bad offset for an NCS configuration register can affect fabric atomics behavior when combined with the mask header.

## Test/Build Signals

Build-time validation is successful preprocessing wherever DF 4.15 NCS configuration is referenced. Runtime validation should confirm register reads/writes through base index `4` reach `NCSConfigurationRegister1` and preserve unrelated bits.
