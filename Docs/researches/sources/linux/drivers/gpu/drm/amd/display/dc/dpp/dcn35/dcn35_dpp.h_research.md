# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.h

## Purpose
This header defines the small DCN3.5 DPP register-field extension and declares DCN3.5-specific DPP APIs. It builds on DCN3.2 and adds fields for fine-grain clock gating and display-clock gate workaround handling.

## Important APIs and Data Structures
- `DPP_REG_LIST_SH_MASK_DCN35` extends the DCN3 common mask list with `DPP_FGCG_REP_DIS` and `DISPCLK_R_GATE_DISABLE`.
- `DPP_REG_FIELD_LIST_DCN35` wraps the DCN3 field list and adds `DPP_FGCG_REP_DIS`.
- `struct dcn35_dpp_shift` and `struct dcn35_dpp_mask` provide generation-specific shift/mask tables.
- Declared APIs are `dpp35_dppclk_control`, `dpp35_construct`, `dpp35_set_fgcg`, and `dpp35_program_bias_and_scale_fcnv`.

## Control Flow
- Resource register-table code uses the macros to generate DCN3.5 shift/mask data, then passes it to `dpp35_construct`.
- The implementation casts the DCN3.5 shift/mask pointers back to DCN3-compatible pointers when calling `dpp32_construct`.
- Vtable consumers call the declared functions through generic DPP function pointers or direct generation-specific hooks.

## Dependencies
- Includes `dcn32/dcn32_dpp.h`, inheriting the DCN3 object layout and DCN3.2 constructor contract.
- Depends on common DPP, DC context, and bias/scale types from the display core.
- Uses generated register-field macros and names from ASIC register headers.

## Integration Points
- Used by `dcn35_dpp.c` and by later DCN4.2 code that reuses `dpp35_dppclk_control` and FCNV bias/scale programming.
- The register field macros must align with the generated register definitions for the DCN3.5 ASIC family.

## Risks
- The struct layout depends on the DCN3 field list being first; incompatible macro edits can break casts in construction.
- Duplicate `DPP_FGCG_REP_DIS` mask entries are present in the macro, so cleanup must be careful not to change generated table expectations accidentally.
- Header guard close comment differs from the guard spelling style but is harmless; functional changes here have wide compile impact.

## Test and Build Signals
- Compilation with DCN3.5 resources enabled is the main signal for macro and prototype correctness.
- Runtime validation should check DPP clock control, FGCg state, and FCNV bias/scale register writes on DCN3.5 hardware or emulation.
