# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_7_0_offset.h

## Purpose

This UMC 8.7.0 register offset header names GECC counter and MCA UMC status/address registers for AMDGPU memory-controller error handling. It provides symbolic `mm*` register offsets and base indices so driver code can access UMC error telemetry without raw constants.

## Important APIs/Data Structures

The file defines preprocessor macros under `_umc_8_7_0_OFFSET_HEADER`.

- `mmUMCCH0_0_GeccErrCntSel` at `0x0328`, base index `0`.
- `mmUMCCH0_0_GeccErrCnt` at `0x0329`, base index `0`.
- `mmMCA_UMC_UMC0_MCUMC_STATUST0` at `0x03c2`, base index `0`.
- `mmMCA_UMC_UMC0_MCUMC_ADDRT0` at `0x03c4`, base index `0`.

Unlike UMC 8.10.0 in this subset, this header uses the `mm` prefix and does not define a GECC control/fatal-control register.

## Control Flow

The file has no runtime control flow. The preprocessor exposes register names, and external AMDGPU code performs the actual sequence: select/enable GECC counters, read counter values, read MCA status, and read MCA address when status indicates a valid address.

## Dependencies

There are no direct includes or type dependencies. Correct use depends on AMDGPU register-access helpers, generation-specific ASIC selection, and `umc_8_7_0_sh_mask.h` for the bit fields in these registers.

## Integration Points

The header integrates with UMC RAS paths for correctable/uncorrectable error counting and MCA record extraction. The MCA status/address offsets are especially important for memory-error decode paths that need error class, validity flags, and faulting address information.

## Risks

All definitions are raw hardware contracts. A wrong base index or offset can misread error state or touch a different register. The `mm*` prefix and base-index-0 convention differ from UMC 8.10.0's `reg*` base-index-2 convention, so generation mixing is a real integration risk. Since no `GeccCtrl` offset is provided, callers must not assume fatal-control support from this header.

## Test/Build Signals

Build coverage should confirm inclusion and macro spelling. Runtime signals include GECC counter sampling, MCA status/address extraction, and RAS reporting on UMC 8.7.0 hardware. Static checks can verify that the four `mm*` register macros each have a `_BASE_IDX` macro.
