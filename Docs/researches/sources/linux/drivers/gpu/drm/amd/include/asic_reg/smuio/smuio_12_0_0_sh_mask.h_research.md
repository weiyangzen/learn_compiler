# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_sh_mask.h

## Purpose
This generated SMUIO 12.0.0 shift/mask header defines bit fields for the two registers named in `smuio_12_0_0_offset.h`. Its main purpose is to let driver code decode GFXOFF and GFX RLC clock/power-gating status without hard-coded bit arithmetic.

## Important APIs/Data Structures
- Include guard: `_smuio_12_0_0_SH_MASK_HEADER`.
- `SMUIO_GFX_MISC_CNTL__PWR_GFXOFF_STATUS__SHIFT` is `0x1` and its mask is `0x00000006`.
- `PWR_MISC_CNTL_STATUS__PWR_GFX_RLC_CGPG_EN__SHIFT` is `0x0` and its mask is `0x00000001`.
- `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS__SHIFT` is `0x1` and its mask is `0x00000006`.
- Both registers expose `PWR_GFXOFF_STATUS` with the same shift and mask, allowing shared decode logic when the correct register source is selected.

## Control Flow
The header has no runtime flow. The intended flow is a register read followed by field extraction: mask with `PWR_GFXOFF_STATUS_MASK`, shift by `PWR_GFXOFF_STATUS__SHIFT`, and interpret the resulting status value. For `PWR_MISC_CNTL_STATUS`, callers can also check bit 0 for `PWR_GFX_RLC_CGPG_EN`.

## Dependencies
- Requires only macro expansion.
- Depends on `smuio_12_0_0_offset.h` for the corresponding register addresses and base indexes.
- Depends on higher-level AMDGPU power-management code to interpret the encoded status values meaningfully.

## Integration Points
- Supports GFXOFF status reporting and power-state logic for SMUIO 12.0.0 ASICs.
- The duplicate `PWR_GFXOFF_STATUS` layout across `SMUIO_GFX_MISC_CNTL` and `PWR_MISC_CNTL_STATUS` can support fallback or ASIC-specific choice of source register.
- The RLC CGPG enable field connects SMUIO status to graphics runlist/controller power-gating state.

## Risks
- The macros expose only status-field position, not enum meanings. Callers must obtain the legal status values elsewhere.
- A two-bit `PWR_GFXOFF_STATUS` field can be mishandled if consumers treat it as a boolean.
- Register base index is not present in this file; consumers must pair these masks with the correct offset header to avoid reading an unintended register.

## Test/Build Signals
- No direct tests are included.
- Compile-time coverage catches misspelled macro names.
- Runtime validation should observe expected transitions in GFXOFF and RLC CGPG status during power-management tests on SMUIO 12.0.0 hardware.
