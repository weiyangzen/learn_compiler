# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.h

## Purpose

This header defines the DCN10 HUBP register model, field mask/shift model, state capture structures, object layout, and public function prototypes. It is the base HUBP generation header used directly by DCN10 and reused by later DCN20/DCN201/DCN21/DCN30 code for common register lists, common field lists, and shared helper declarations.

## Important APIs and Data Structures

- `TO_DCN10_HUBP()` casts a generic `struct hubp *` to `struct dcn10_hubp *`.
- `HUBP_REG_LIST_DCN`, `HUBP_REG_LIST_DCN_VM`, and `HUBP_REG_LIST_DCN10` generate register address tables for common HUBP registers, VM registers, and DCN10-specific registers.
- `HUBP_COMMON_REG_VARIABLE_LIST` declares the register table members used by `struct dcn_mi_registers` and later-generation register structs.
- `HUBP_MASK_SH_LIST_DCN_SHARE_COMMON`, `HUBP_MASK_SH_LIST_DCN`, `HUBP_MASK_SH_LIST_DCN_VM`, and `HUBP_MASK_SH_LIST_DCN10` map symbolic register fields into mask/shift tables.
- `DCN_HUBP_REG_FIELD_BASE_LIST` and `DCN_HUBP_REG_FIELD_LIST` define field members for shift and mask structs.
- `struct dcn_hubp_reg_state` is a broad register dump container used by later generations as well as DCN10-derived code.
- `struct dcn_hubp_state` stores decoded DLG, TTU, RQ, pixel format, address, viewport, DCC, blank, clock, underflow, and flip state.
- `struct dcn10_hubp` embeds the generic `struct hubp`, a `struct dcn_hubp_state`, and pointers to register/shift/mask tables.

## Control Flow

The header itself has no runtime control flow, but it shapes runtime dispatch by declaring the functions implemented in `dcn10_hubp.c`. Generated ASIC resource code typically expands the register and mask/shift macros into static tables, passes those tables to `dcn10_hubp_construct()`, and then generic display code invokes the installed HUBP vtable. Later headers include this file and reuse its common macro layers before adding generation-specific registers and fields.

## Dependencies

The header includes `hubp.h` and assumes register-generation macros such as `SRI`, `SR`, and register-field token concatenation are available in includers. It depends on many display core types declared elsewhere, including `struct dc_context`, `struct dc_tiling_info`, `struct plane_size`, `struct dc_plane_dcc_param`, `struct dc_plane_address`, cursor types, VM aperture/context types, and DML register structs.

## Integration Points

This header is a shared contract between ASIC-specific register table generation and the C implementations for DCN10 and descendants. DCN20, DCN201, and DCN21 headers explicitly include it, and DCN30 code includes descendant headers that build on its structures. The public prototypes let later generations reuse DCN10 helpers for DCC, tiling, size, pixel format, viewport, cursor, state readback, blanking, underflow, reset, and flip interrupt paths.

## Risks

- Macro-generated register and field tables must stay aligned with implementation assumptions; missing optional registers are sometimes handled by `if (REG(...))`, but many fields are assumed present.
- The header contains both legacy misspelled register names such as `PREFETCH_SETTINS` and newer `PREFETCH_SETTINGS`; code paths must check the right variant for each ASIC.
- Field-list changes affect multiple generations because later headers reuse these macros.
- `struct dcn_hubp_reg_state` includes fields beyond DCN10, so users must avoid assuming every register is valid for every ASIC.

## Test and Build Signals

Build success of all HUBP generations is the primary signal because macro expansion errors surface at compile time. Useful runtime signals include correct register table addresses for generated ASIC instances, successful construction with non-null register/shift/mask pointers, and valid readback through `struct dcn_hubp_state` or `struct dcn_hubp_reg_state`. Tests should compile DCN10 and descendant HUBP files together to catch shared macro drift.
