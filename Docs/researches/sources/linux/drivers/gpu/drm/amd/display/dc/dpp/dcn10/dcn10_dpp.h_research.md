# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.h

## Purpose

This header defines the DCN 1.0 display pipe processor (DPP) hardware contract used by the AMD display driver. It maps DPP register addresses, shift values, and masks into typed tables and declares the public DCN10 DPP operations consumed by implementation files.

The file is not an algorithmic implementation. Its main job is to keep register layout, field layout, base data structures, and exported function prototypes synchronized across scaler, color-management, cursor, converter, and construction code.

## Important APIs and Data Structures

- `TO_DCN10_DPP(dpp)` converts the generic `struct dpp *` base pointer into `struct dcn10_dpp *`.
- `TF_REG_LIST_DCN(id)` lists common DCN transform/scaler/color/converter/cursor registers.
- `TF_REG_LIST_DCN10(id)` extends the common list with DCN10-specific COMA/COMB, OCSC, regamma, input gamma, cursor, and CM output-control registers.
- `TF_REG_LIST_SH_MASK_DCN(mask_sh)` and `TF_REG_LIST_SH_MASK_DCN10(mask_sh)` define the register-field names used to populate shift and mask tables.
- `TF_REG_FIELD_LIST(type)` expands the complete field set into either `uint8_t` shifts or `uint32_t` masks.
- `struct dcn_dpp_registers` holds the generated register-address table.
- `struct dcn_dpp_shift` and `struct dcn_dpp_mask` hold field shift and mask tables.
- `struct dcn10_dpp` embeds `struct dpp base` and keeps register tables, scaler filter cache pointers, line-buffer limits, cached scaler data, and cached PWL data.
- `enum dcn10_input_csc_select` identifies bypass, ICSC, and COMA input CSC selections.
- Function prototypes expose cursor programming, scaler setup, line-buffer partition math, degamma/regamma programming, input CSC, gamut remap, bias/scale, construction, read/reset, DPP clock control, HDR multiplier, and full bypass.

## Control Flow

The header supports a common polymorphic pattern. Higher-level display code calls methods through `struct dpp_funcs` on the generic `struct dpp`, while DCN10 implementation code casts that base object with `TO_DCN10_DPP` and dereferences the register, shift, and mask tables declared here.

Register access flow is indirect:

1. ASIC-specific code builds `struct dcn_dpp_registers`, `struct dcn_dpp_shift`, and `struct dcn_dpp_mask` using the macro lists.
2. `dpp1_construct()` stores those tables into `struct dcn10_dpp`.
3. Implementation files use macros such as `REG(reg)` and `FN(reg, field)` to resolve concrete register addresses and bit fields.
4. Color, scaler, cursor, and converter functions program hardware without hardcoding per-instance register names.

## Dependencies

- Includes `dpp.h` for the generic base object, capability structure, function table types, and common DPP-facing data types.
- Relies on generated register macros such as `SRI`, register names, and field names supplied by the AMD display register-header generation flow.
- Prototypes reference shared display types including `dc_context`, `dc_cursor_attributes`, `scaler_data`, `pwl_params`, `dc_gamma`, `dpp_grph_csc_adjustment`, `dc_bias_and_scale`, and `dcn_dpp_state`.
- The line-buffer constants `LB_TOTAL_NUMBER_OF_ENTRIES` and `LB_BITS_PER_ENTRY` are consumed by constructors and scaler-capability paths.

## Integration Points

- `dcn10_dpp_cm.c` implements most color-management prototypes declared here.
- `dcn10_dpp_dscl.c` implements scaler and line-buffer prototypes declared here.
- Other DCN10 DPP source files outside this work item are expected to implement cursor, converter setup, construction, state read/reset, clock control, and tap selection declarations.
- `dcn20_dpp.h` includes this header and reuses `TF_REG_LIST_DCN`, common field lists, base register variables, line-buffer constants, and several DCN10 helper APIs.
- `dcn201_dpp.h` indirectly inherits these definitions through the DCN20 header.

## Risks

- The macro lists are large and order-sensitive. A missing register or mismatched field name can compile in one ASIC configuration but fail or misprogram hardware in another.
- Several definitions mix common DCN fields with DCN10-only fields. Reuse by later generations must account for missing or renamed hardware fields.
- `struct dcn10_dpp` caches scaler data and filter pointers. Callers that bypass the standard scaler entry points can leave cache state inconsistent with hardware.
- The line-buffer constants include a comment saying the tap values are provisional. Any capability logic that treats these constants as universal may be inaccurate for later ASICs.
- Register-field aliases such as `TF2_SF` exist for corner cases, so mechanical renaming or field-list generation is fragile.

## Test and Build Signals

- Strong compile signal: all macro-expanded register and field names must resolve for the targeted DCN10 register headers.
- Strong link signal: every prototype referenced by a DPP function table must be implemented by the selected object files.
- Hardware-facing validation should exercise scaler programming, degamma/regamma, input CSC, gamut remap, cursor paths, and bypass mode because the header ties all of these to shared field tables.
- Static checks should watch for duplicate or missing fields in the shift/mask lists, especially where DCN20/DCN201 inherit the common DCN10 definitions.
