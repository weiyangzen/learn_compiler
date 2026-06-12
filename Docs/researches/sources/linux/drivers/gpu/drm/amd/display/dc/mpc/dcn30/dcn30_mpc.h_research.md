# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h

## Purpose

This header defines the DCN3 MPC register, mask/shift, structure, and public API surface. It extends the DCN2 MPC model with DWB mux controls, MPC output rate-control fields, MPCC gamut remap, OGAM DCN3 register layout, RMU shaper/3DLUT blocks, memory low-power fields, and DCN3.2-compatible MCM register declarations embedded in the shared `dcn30_mpc_*` structures.

## Important APIs/Data Structures

- `MAX_RMU` declares the maximum RMU register array size used by this register model.
- `TO_DCN30_MPC()` casts `struct mpc` to `struct dcn30_mpc`.
- Register-list macros include `MPC_REG_LIST_DCN3_0`, `MPC_OUT_MUX_REG_LIST_DCN3_0`, `MPC_RMU_GLOBAL_REG_LIST_DCN3AG`, `MPC_RMU_REG_LIST_DCN3AG`, `MPC_DWB_MUX_REG_LIST_DCN3_0`, and DCN3.2 variable extensions.
- `MPC_REG_VARIABLE_LIST_DCN3_0` adds DWB, gamut remap, RMU shaper, RMU 3DLUT, OGAM control, and CSC coefficient format registers over DCN2.
- `MPC_REG_VARIABLE_LIST_DCN32` and `MPC_REG_FIELD_LIST_DCN32` define MCM shaper, 3DLUT, 1DLUT, movable color-management location, and memory-power registers used by DCN3.2 code while stored in `struct dcn30_mpc_registers`.
- `struct dcn30_mpc` embeds `struct mpc base`, register metadata pointers, MPCC count, and RMU count.
- Public declarations cover construction, initialization, OGAM, denorm, CSC, DWB, RMU muxing, shaper, 3DLUT, gamut remap, and register-state reads.

## Control Flow

The header provides the compile-time contract used by `dcn30_mpc.c` and later-generation code. ASIC files expand the register-list macros into concrete register address tables, populate mask/shift tables, then call `dcn30_mpc_construct` or later-generation constructors. Runtime control flows through function-table callbacks declared here: initialization, color-programming operations, mux operations, memory power, and state inspection.

## Dependencies

The header includes `dcn20/dcn20_mpc.h`, inheriting DCN2 register lists and public types. It depends on the AMD Display Core register macro system (`SR`, `SRII`, `SRII_DWB`, `SF`, `BASE`) being defined by including contexts. API declarations depend on shared color-management structures such as `struct pwl_params`, `struct tetrahedral_params`, `struct mpc_grph_gamut_adjustment`, `struct mpc_dwb_flow_control`, and `struct dcn_mpc_reg_state`.

## Integration Points

This file is a central integration point for DCN3 and DCN3-derived MPC implementations. `dcn30_mpc.c` consumes all primary declarations. `dcn32_mpc.c/.h` reuse `struct dcn30_mpc`, `struct dcn30_mpc_registers`, and many `mpc3_*` functions. `dcn401` and `dcn42` also build on the DCN30/DCN32 register and function model, extending it with newer gamut and RMCM controls.

## Risks

The macro-heavy register model is fragile: duplicated or omitted fields can break generated initializers, while wrong field mappings can compile but write wrong hardware bits. The header carries multiple generation variants (`DCN3_0`, `DCN30`, `DCN303`, `DCN32`) in one structure, so maintainers must ensure each ASIC only supplies fields valid for its register blocks and masks optional fields before use. RMU-related definitions assume hardware-specific block counts and mux status semantics.

## Test/Build Signals

A successful AMDGPU Display Core build for DCN3, DCN3.03, DCN3.2, and later ASICs is the main structural signal. Compile errors in register table initializers or missing members in `dcn30_mpc_registers`, `dcn30_mpc_shift`, or `dcn30_mpc_mask` indicate macro mismatch. Hardware validation should cover DWB, OGAM, gamut remap, RMU shaper/3DLUT, MCM 1DLUT/3DLUT, and low-power register paths for ASICs that include these fields.
