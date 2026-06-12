# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h

## Purpose
This header defines the DCN3 DPP register map, field lists, register metadata structures, object container, and public APIs shared by DCN3.0 and later DPP implementations. It is the main contract between generated register tables and the DCN3 DPP implementation files.

## Important APIs and Data Structures
- `TO_DCN30_DPP` converts a base `struct dpp *` into `struct dcn3_dpp *`.
- `DPP_REG_LIST_DCN30_COMMON`, `DPP_REG_LIST_DCN30`, `DPP_REG_LIST_SH_MASK_DCN30_COMMON`, `DPP_REG_LIST_SH_MASK_DCN30_UPDATED`, and `DPP_REG_FIELD_LIST_DCN3` enumerate register addresses and bit fields.
- `struct dcn3_dpp_registers`, `struct dcn3_dpp_shift`, and `struct dcn3_dpp_mask` hold the generated register address, shift, and mask tables used by `REG_*` macros.
- `struct dcn3_dpp` embeds `struct dpp base` and stores register metadata plus cached scaler/filter/LUT state.
- Declared APIs include construction, state reads, CNVC setup, pre-degamma, post CSC, cursor setup, HDR multiplier, CM bias/dealpha, GAMCOR LUT, gamut remap get/set, and tap selection.

## Control Flow
- Resource code instantiates register, shift, and mask tables from the macros, then passes them into `dpp3_construct`.
- Implementation files dereference `tf_regs`, `tf_shift`, and `tf_mask` through local `REG` and `FN` macros to access hardware.
- Later DCN generations include this header and either reuse `struct dcn3_dpp` directly or cast their expanded shift/mask structures back to DCN3-compatible shapes.

## Dependencies
- Includes `dcn20/dcn20_dpp.h`, so it inherits DPP base types, DCN2 register lists, and common scaler/color declarations.
- Depends on common AMD DC types such as `struct dc_context`, `struct scaler_data`, `struct pwl_params`, `struct dcn_dpp_state`, `struct dc_cursor_attributes`, and color-space enums from surrounding display core headers.
- Register macros depend on generated ASIC register naming conventions such as `SRI`, `TF_SF`, and `TF2_SF`.

## Integration Points
- Consumed by `dcn30_dpp.c`, `dcn30_dpp_cm.c`, `dcn32_dpp.c`, `dcn35_dpp.c`, `dcn401_dpp.c`, and downstream resource files.
- The field-list macros are a compile-time integration point with generated register headers; missing or renamed fields break builds immediately.
- The public prototypes define the functions that later ASIC generations reuse in their own `dpp_funcs` tables.

## Risks
- Register list macros are long and easy to desynchronize from implementation expectations, especially duplicate or generation-specific fields.
- Casting expanded generation-specific shift/mask structures to `struct dcn3_dpp_shift` or `struct dcn3_dpp_mask` assumes compatible prefix layout.
- Adding fields to `DPP_REG_FIELD_LIST_DCN3` can affect multiple downstream structures and all consumers using `FN`.
- Header-level changes have a wide blast radius across DCN3, DCN3.2, DCN3.5, DCN4.01, and DCN4.2 DPP code.

## Test and Build Signals
- Primary signal is successful kernel/AMD DC compilation for all ASIC families using this header.
- Linkage failures point to prototype/vtable mismatches; compile failures point to missing generated register fields or incompatible structure layout.
- Runtime smoke coverage should include DPP construction and basic color/scaler setup on each generation that includes the header.
