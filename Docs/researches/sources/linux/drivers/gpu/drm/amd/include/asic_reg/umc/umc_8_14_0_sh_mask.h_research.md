# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_8_14_0_sh_mask.h

## Purpose

This UMC 8.14.0 field header defines bit shifts and masks for the GECC counter selection and GECC counter registers. It is the field companion for `umc_8_14_0_offset.h` and supports the limited GECC telemetry surface exposed for this ASIC register version.

## Important APIs/Data Structures

The file exports `__SHIFT` and `_MASK` macros only.

- `UMCCH0_GeccErrCntSel__GeccErrInt` occupies bits `13:12` with mask `0x00003000L`.
- `UMCCH0_GeccErrCntSel__GeccErrCntEn` occupies bit `15`.
- `UMCCH0_GeccErrCntSel__PoisonCntEn` occupies bits `17:16`.
- `UMCCH0_GeccErrCnt__GeccErrCnt` occupies bits `15:0`.
- `UMCCH0_GeccErrCnt__GeccUnCorrErrCnt` occupies bits `31:16`.

No MCA status/address or GECC fatal-control fields are defined in this version of the header.

## Control Flow

There is no executable flow. Driver code applies these constants in read-modify-write or decode operations. The external sequence is to configure `GeccErrCntSel`, enable GECC or poison counting, then read the split 16-bit correctable and uncorrectable counter fields from `GeccErrCnt`.

## Dependencies

This header has no includes and no local types. It depends on consumers selecting the UMC 8.14.0 offset header and using register helpers that preserve unrelated bits when changing enable fields. The field names are generation-specific and use `UMCCH0_` rather than `UMCCH0_0_`.

## Integration Points

The header integrates with AMDGPU RAS accounting for UMC GECC events. Counter-enable fields drive hardware collection, while the two counter fields feed error reporting, health monitoring, and possible threshold policy in code outside this file.

## Risks

The field layout is narrow but still hardware-critical. Writing `GeccErrCntSel` without preserving bits could change poison counting or interrupt selection unintentionally. The missing MCA fields are a generation distinction, not an invitation to reuse another file's MCA masks. Counter fields are 16-bit wide, so callers must handle wraparound or periodic sampling outside this header.

## Test/Build Signals

Build signals are successful macro references from UMC 8.14.0 paths. Runtime signals include enabling GECC/poison counting, reading both halves of `GeccErrCnt`, and checking that no code path requires MCA field macros for this generation.
