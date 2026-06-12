# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_offset.h

## Purpose
This generated SMUIO 12.0.0 offset header defines addresses for two power/GFX status registers. It is a compact address map used by AMDGPU code that needs to inspect GFXOFF and related power-state information on this ASIC generation.

## Important APIs/Data Structures
- Include guard: `_smuio_12_0_0_OFFSET_HEADER`.
- `mmSMUIO_GFX_MISC_CNTL` at offset `0x00c8`, base index `0`.
- `mmPWR_MISC_CNTL_STATUS` at offset `0x0183`, base index `1`.
- The two different base indexes show that this header spans two register apertures or address bases even though it contains only two registers.

## Control Flow
There is no executable control flow. Consumers select one of the two address macros, combine it with the associated `_BASE_IDX`, and read the register through AMDGPU MMIO helpers. The companion mask header identifies the relevant status bits after the register value is read.

## Dependencies
- Requires only C preprocessor support.
- Depends on AMDGPU register access infrastructure to interpret `mm*` names and base indexes.
- Pairs with `smuio_12_0_0_sh_mask.h` for field definitions.

## Integration Points
- `mmSMUIO_GFX_MISC_CNTL` integrates with code that reads SMUIO-side GFX miscellaneous control/status information.
- `mmPWR_MISC_CNTL_STATUS` integrates with power-management status paths and uses base index `1`, making correct base selection important.
- The file's narrow scope suggests it supports targeted GFXOFF or power-status logic rather than a complete SMUIO register map.

## Risks
- The base-index split is easy to misuse if callers copy only offsets and ignore `_BASE_IDX`.
- Since this header does not define fields, using it without `smuio_12_0_0_sh_mask.h` encourages hard-coded bit values in consumers.
- ASIC-version confusion can be subtle: the same logical register may move across versions, and this file only documents the 12.0.0 offsets.

## Test/Build Signals
- No direct tests are present.
- Build coverage verifies macro availability for SMUIO 12.0.0 call sites.
- Runtime signals are correct GFXOFF and power-state reporting from hardware paths that read the two registers.
