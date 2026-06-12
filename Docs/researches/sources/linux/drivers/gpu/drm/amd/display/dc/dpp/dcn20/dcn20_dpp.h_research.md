# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.h

## Purpose

This header defines the DCN20 DPP register contract, data structures, enums, and exported APIs. It builds on the DCN10 DPP header and extends the DPP model with DCN20 color pipeline blocks such as blend gamma, shaper LUT, 3D LUT, expanded input/gamut double-buffering, alpha keying, 2-bit alpha LUT, and OBUF memory control.

The file is the integration boundary between ASIC-specific register lists and the implementation files `dcn20_dpp.c` and `dcn20_dpp_cm.c`.

## Important APIs and Data Structures

- `TO_DCN20_DPP(dpp)` casts the generic base DPP object to `struct dcn20_dpp`.
- `TF_REG_LIST_DCN20_COMMON(id)` adds blend gamma, 3D LUT, and shaper LUT registers.
- `TF_REG_LIST_DCN20_COMMON_UPDATED(id)` lists updated blend-gamma write and slope registers.
- `TF_REG_LIST_DCN20_COMMON_APPEND(id)` adds alternate B-bank gamut-remap and input-CSC matrix registers.
- `TF_REG_LIST_DCN20(id)` combines DCN common registers with DCN20 additions and converter/keyer/OBUF registers.
- `TF_REG_LIST_SH_MASK_DCN20_COMMON(mask_sh)`, `TF_REG_LIST_SH_MASK_DCN20_UPDATED(mask_sh)`, and `TF_REG_LIST_SH_MASK_DCN20(mask_sh)` define field names for shift and mask tables.
- `TF_REG_FIELD_LIST_DCN2_0(type)` expands DCN20 field metadata into shift or mask structures.
- `struct dcn2_dpp_registers`, `struct dcn2_dpp_shift`, and `struct dcn2_dpp_mask` hold generated register metadata.
- `struct dcn20_dpp` embeds `struct dpp base`, register metadata, scaler filter caches, line-buffer metadata, a display clock gating flag, cached scaler data, and cached PWL data.
- `enum dcn20_input_csc_select` distinguishes input CSC bypass, ICSC A, and ICSC B.
- `enum dcn20_gamut_remap_select` distinguishes gamut bypass, coefficient bank A, and coefficient bank B.
- Prototypes expose construction, state readback, degamma, gamut remap, input CSC, blend LUT, shaper LUT, 3D LUT, alpha keyer, line-buffer partition math, cursor attributes, HDR multiplier, and OBUF power.

## Control Flow

The header supports two layers of control flow:

1. Macro expansion creates ASIC-instance register tables and field metadata.
2. Runtime construction stores those tables in `struct dcn20_dpp`, after which implementation code uses register helper macros to program hardware through the generic DPP function table.

Color pipeline declarations follow the DCN20 hardware order:

1. Degamma and input CSC/gamut remap prepare input color.
2. Shaper LUT and 3D LUT support advanced color transforms.
3. Blend gamma handles the output-side LUT path in this DPP generation.
4. HDR multiplier and converter/keyer/cursor functions sit alongside the color blocks.

The A/B enum definitions describe the double-buffering model used by `dcn20_dpp_cm.c` for input CSC and gamut remap.

## Dependencies

- Includes `dcn10/dcn10_dpp.h` and reuses common DPP structures, constants, register macros, and DCN10 helper prototypes.
- Relies on generated AMD display register definitions for every listed register and field.
- API signatures depend on shared types such as `dc_context`, `dcn_dpp_state`, `pwl_params`, `tetrahedral_params`, `dpp_grph_csc_adjustment`, `out_csc_color_matrix`, `cnv_color_keyer_params`, `scaler_data`, `spl_scaler_data`, and `dc_cursor_attributes`.

## Integration Points

- `dcn20_dpp.c` implements construction, converter setup, state read, OBUF power, alpha keyer, cursor attributes, and line-buffer partition functions declared here.
- `dcn20_dpp_cm.c` implements the DCN20 color-management prototypes declared here.
- `dcn201_dpp.h` aliases the DCN20 register and field lists for DCN201.
- `dcn201_dpp.c` reuses multiple DCN20 APIs declared here in its function table.
- DCN20 code still reuses common DCN10 register definitions and helper APIs where hardware behavior is compatible.

## Risks

- The header inherits a large common field set from DCN10 and adds a large DCN20 field set. Any generated-register drift can break builds or cause wrong shifts/masks.
- `DPP_DCN2_REG_VARIABLE_LIST` and `DPP_DCN2_REG_VARIABLE_LIST_CM_APPEND` must stay aligned with the macro register lists. Missing a variable means implementation code can compile only if the field is unused.
- A/B bank enums are tightly coupled to hardware status encodings read by implementation code.
- DCN201 directly reuses these macro lists, so changes intended only for DCN20 can affect DCN201.
- No behavior is enforced in the header; incorrect function-table wiring in constructors can silently route a generation to incompatible helper code.

## Test and Build Signals

- Build checks should instantiate the macro lists for each supported DCN20 instance and validate all register symbols and field symbols exist.
- Link checks should ensure every declared exported API has one implementation in the selected build.
- Static validation should compare field-list declarations against implementation references in `dcn20_dpp.c` and `dcn20_dpp_cm.c`.
- Runtime register tests should focus on the new DCN20 fields: blend gamma, shaper, 3D LUT, alternate CSC/gamut banks, alpha keyer, and OBUF memory control.
