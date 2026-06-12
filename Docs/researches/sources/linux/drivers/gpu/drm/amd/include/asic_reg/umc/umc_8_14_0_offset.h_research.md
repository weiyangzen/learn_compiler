# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_14_0_offset.h

## Purpose

This UMC 8.14.0 offset header provides symbolic addresses for the GECC error-counter selection and count registers. Compared with nearby UMC generations in this subset, it is intentionally narrow: it does not publish MCA status/address offsets or GECC fatal-control offsets.

## Important APIs/Data Structures

The file contains only four macro definitions under `_umc_8_14_0_OFFSET_HEADER`.

- `regUMCCH0_GeccErrCntSel` is defined at offset `0x0328`.
- `regUMCCH0_GeccErrCntSel_BASE_IDX` is `0`.
- `regUMCCH0_GeccErrCnt` is defined at offset `0x0329`.
- `regUMCCH0_GeccErrCnt_BASE_IDX` is `0`.

The naming drops the `CH0_0` instance qualifier used by 8.10.0 and 8.7.0 variants.

## Control Flow

There is no executable control flow. Inclusion exposes two register offsets and their base indices. External AMDGPU code uses them to select GECC counter behavior and then read accumulated correctable or uncorrectable GECC counts.

## Dependencies

The header has no direct includes or type dependencies. It must be paired with `umc_8_14_0_sh_mask.h` for field definitions and with the AMDGPU register-access path that understands `reg*` register macros and base index `0`.

## Integration Points

The integration surface is UMC ECC telemetry. RAS or diagnostics code can enable and read GECC counters for UMC 8.14.0 hardware. The base-index and symbol-name changes are important for generation-specific register selection code that may also include older UMC headers.

## Risks

The smaller published surface means code ported from UMC 8.10.0 must not assume MCA status/address or fatal-control macros exist here. Mixing this offset header with another generation's mask header can compile if names are similar but target the wrong symbol set. The base index differs from 8.10.0, so hard-coded base-index assumptions are risky.

## Test/Build Signals

Static build signals are successful inclusion and references to both `regUMCCH0_*` symbols. Runtime validation should check GECC counter selection and counter reads on UMC 8.14.0 hardware. Attempts to use missing MCA or GECC fatal-control registers should fail at compile time if generation-specific code is correctly guarded.
