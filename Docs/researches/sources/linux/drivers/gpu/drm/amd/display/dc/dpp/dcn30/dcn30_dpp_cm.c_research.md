# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp_cm.c

## Purpose
This file implements DCN3 DPP color-management functions for GAMCOR, CM dealpha/bias, HDR multiplier, and gamut remap. It is paired with `dcn30_dpp.c`, separating core color block programming from converter/scaler/LUT orchestration.

## Important APIs and Data Structures
- Public APIs are `dpp3_program_gamcor_lut`, `dpp3_program_cm_dealpha`, `dpp3_program_cm_bias`, `dpp3_set_hdr_multiplier`, `dpp3_cm_set_gamut_remap`, and `dpp3_cm_get_gamut_remap`.
- Internal helpers include `dpp3_enable_cm_block`, `dpp30_get_gamcor_current`, `dpp3_program_gammcor_lut`, `dpp3_power_on_gamcor_lut`, `dpp3_gamcor_reg_field`, `dpp3_configure_gamcor_lut`, `program_gamut_remap`, and `read_gamut_remap`.
- Uses `struct dcn3_xfer_func_reg` to describe the register set for programmable transfer functions and `struct color_matrices_reg` for CSC/gamut matrices.
- Uses `struct pwl_params`, `struct CM_bias_params`, and `struct dpp_grph_csc_adjustment` as caller-facing color programming inputs.

## Control Flow
- GAMCOR programming first enables or bypasses the CM block, powers the LUT memory, chooses the inactive RAM based on current hardware state, programs transfer-function control registers, writes PWL base values, and switches `CM_GAMCOR_SELECT`.
- Null GAMCOR parameters disable the block and may defer memory power-down through `dpp_base->deferred_reg_writes`.
- Gamut remap bypasses for non-software adjustment types; for software matrices it converts fixed-point matrix coefficients to hardware register values, chooses a coefficient set based on current mode, programs the matrix, and enables that set.
- Gamut readback reads the current coefficient set and converts hardware matrix values back to fixed-point form for callers.

## Dependencies
- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn30/dcn30_dpp.h`, `basics/conversion.h`, and `dcn30/dcn30_cm_common.h`.
- Depends on common CM helper functions for matrix and transfer-function programming.
- Uses display debug flags such as `cm_in_bypass`, `enable_mem_low_power.bits.cm`, and DC caps such as `ips_v2_support`.

## Integration Points
- `dcn30_dpp.c` exposes these functions through `dcn30_dpp_funcs`; later DCN3.2, DCN3.5, DCN4.01, and DCN4.2 vtables reuse several of them.
- Gamut remap and readback integrate with higher-level graphics color adjustment paths.
- GAMCOR LUT programming is part of plane color pipeline updates and relies on frame-synchronized RAM switching.

## Risks
- The RAM A/B selection logic must match hardware `MODE_CURRENT` and `SELECT_CURRENT`; wrong selection can overwrite the active LUT.
- Memory low-power handling differs between normal and IPS v2 paths and can create hard-to-reproduce blanking/color bugs.
- Matrix conversions require correct fixed-point interpretation; coefficient format drift will silently alter color output.
- Null parameter bypass behavior may be mistaken for a programming failure by callers if not handled consistently.

## Test and Build Signals
- Build with AMD DC enabled should catch missing CM register fields and helper prototype changes.
- Runtime checks should validate programmable gamma, bypass transitions, gamut adjustment set/readback, HDR multiplier writes, and memory low-power transitions.
- Useful diagnostics are GAMCOR mode/select current fields, CM bypass state, gamut mode current, and deferred memory flags.
