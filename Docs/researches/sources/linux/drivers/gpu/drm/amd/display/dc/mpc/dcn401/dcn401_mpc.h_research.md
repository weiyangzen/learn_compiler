# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.h

## Purpose

This header defines the DCN4.01 MPC register contract and API additions. It extends the DCN3/DCN3.2 MPC model with first and second MCM gamut-remap register groups, MCM 3DLUT fast-load select/status registers, and a DCN401-specific object type with register, shift, and mask tables.

## Important APIs/Data Structures

- `TO_DCN401_MPC()` casts the generic `struct mpc` to `struct dcn401_mpc`.
- `MPC_REG_VARIABLE_LIST_DCN4_01` expands the inherited DCN3/DCN3.2 register variables and adds first/second MCM gamut-remap coefficient-format, mode, A/B matrix coefficient registers, and fast-load registers.
- `MPC_COMMON_MASK_SH_LIST_DCN4_01` maps fields for the new gamut-remap blocks and fast-load status/select fields.
- `MPC_REG_LIST_DCN4_01_RI` enumerates register-instance entries for the new DCN4.01 fields over the DCN3.2 RI list.
- `MPC_REG_FIELD_LIST_DCN4_01` defines shift/mask members for inherited fields plus new MCM gamut and fast-load fields.
- `struct dcn401_mpc_registers`, `struct dcn401_mpc_shift`, `struct dcn401_mpc_mask`, and `struct dcn401_mpc` define the concrete metadata storage used by `dcn401_mpc.c`.

## Control Flow

The header does not execute code; it defines the metadata needed to construct a DCN401 MPC object and to program DCN4.01-specific color-management blocks. Runtime flow begins with `dcn401_mpc_construct`, then calls generic MPC function-table hooks or the declared helper functions to set CM location, populate LUTs, set LUT modes, configure LUT read/write state, program/read gamut remap matrices, and operate fast-load controls.

## Dependencies

The header includes `dcn30/dcn30_mpc.h` and `dcn32/dcn32_mpc.h`, so it inherits the DCN3/DCN3.2 register model and helper API declarations. It depends on shared MPC color-management enums and structures, including `enum MCM_LUT_ID`, `union mcm_lut_params`, `enum dc_cm_lut_size`, `enum mpcc_gamut_remap_id`, `enum mpcc_gamut_remap_mode_select`, and `struct mpc_grph_gamut_adjustment`.

## Integration Points

ASIC register initialization code expands `MPC_REG_LIST_DCN4_01_RI`, `MPC_REG_VARIABLE_LIST_DCN4_01`, and `MPC_COMMON_MASK_SH_LIST_DCN4_01` to populate a `dcn401_mpc` instance. `dcn401_mpc.c` implements the declared APIs. DCN42 code includes and reuses DCN401 behavior for several non-RMCM MPC function-table slots.

## Risks

The new gamut-remap register groups are large and symmetric, increasing the risk of A/B or first/second block mix-ups. The header declares `mpc401_update_3dlut_fast_load_select` twice, which is benign for matching prototypes but can confuse readers and future edits. `struct dcn401_mpc_registers` appends `MPCC_CONTROL2[MAX_MPCC]`, and users must ensure this register is present for code that needs DCN42-style blending fields.

## Test/Build Signals

Build success validates that generated DCN4.01 register headers contain the expected MCM gamut and fast-load names. Compile errors around `dcn401_mpc_registers` or field masks indicate register-list drift. Runtime validation should exercise LUT populate/mode APIs, fast-load select/status, first and second MCM gamut-remap blocks, OGAM gamut-remap compatibility, and inherited DCN3.2 MCM LUT paths.
