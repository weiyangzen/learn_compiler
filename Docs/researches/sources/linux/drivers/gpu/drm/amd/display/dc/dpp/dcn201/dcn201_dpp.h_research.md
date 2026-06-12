# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn201/dcn201_dpp.h

## Purpose

This header defines the DCN201 DPP wrapper types and constructor declaration. It aliases the DCN20 register, shift, and mask macro lists, then declares DCN201-specific structures that match the DCN20 register shape while keeping a distinct C type and constructor.

The file is intentionally compact. It makes DCN201 reuse DCN20 register metadata while allowing `dcn201_dpp.c` to wire a separate function table and capability set.

## Important APIs and Data Structures

- `TO_DCN201_DPP(dpp)` casts a generic `struct dpp *` to `struct dcn201_dpp *`.
- `TF_REG_LIST_DCN201(id)` aliases `TF_REG_LIST_DCN20(id)`.
- `TF_REG_LIST_SH_MASK_DCN201(mask_sh)` aliases `TF_REG_LIST_SH_MASK_DCN20(mask_sh)`.
- `TF_REG_FIELD_LIST_DCN201(type)` aliases `TF_REG_FIELD_LIST_DCN2_0(type)`.
- `struct dcn201_dpp_shift` and `struct dcn201_dpp_mask` hold field metadata generated from the DCN20 field list.
- `struct dcn201_dpp_registers` holds register addresses generated from `DPP_DCN2_REG_VARIABLE_LIST`.
- `struct dcn201_dpp` embeds `struct dpp base`, register metadata pointers, scaler filter caches, line-buffer metadata, RAM safety flag, cached scaler data, and cached PWL data.
- `dpp201_construct()` is the exported constructor for initializing a DCN201 DPP instance.

## Control Flow

This header participates in construction-time setup:

1. ASIC-specific code uses the DCN201 macro aliases to generate register address, shift, and mask tables.
2. `dpp201_construct()` receives those tables as `const` pointers.
3. The constructed `struct dcn201_dpp` stores the tables and exposes the generic `struct dpp base`.
4. Runtime DPP operations cast the base object back with `TO_DCN201_DPP()` and access the tables.

The control flow is deliberately delegated to `dcn201_dpp.c`; this header only defines the type and macro expansion surface.

## Dependencies

- Includes `dcn20/dcn20_dpp.h`, inheriting DCN20 register lists, field lists, base DPP declarations, and shared type definitions.
- Depends on the same generated register symbols required by DCN20 because all DCN201 macro lists are aliases.
- Uses common shared structures such as `dc_context`, `scaler_data`, and `pwl_params` through the included DCN20/DCN10 headers.

## Integration Points

- `dcn201_dpp.c` implements `dpp201_construct()` and uses the structures declared here.
- Register-generation code can treat DCN201 as a DCN20-shaped DPP by expanding the alias macros.
- Higher-level display code can still distinguish DCN201 at the C type and constructor level.
- The structure layout mirrors the fields needed by reused DCN10/DCN20 helper functions: register metadata, filter cache pointers, line-buffer metadata, scaler cache, and PWL cache.

## Risks

- Because register and field lists are aliases to DCN20, any DCN201 hardware difference not represented by DCN20 metadata cannot be expressed here.
- `DPP_DCN201_REG_VARIABLE_LIST` aliases only `DPP_DCN2_REG_VARIABLE_LIST`; it relies on the included DCN20 definitions to keep register members compatible with implementation usage.
- The footer comment names `__DC_HWSS_DCN201_H__` while the include guard is `__DCN201_DPP_H__`, which is harmless for compilation but can confuse manual audits.
- The struct is similar to `struct dcn20_dpp` but not identical; direct casting between those concrete types would be unsafe.

## Test and Build Signals

- Compile checks should instantiate DCN201 register, shift, and mask tables through the aliases and ensure all DCN20 symbols resolve for DCN201.
- Constructor tests should verify the concrete DCN201 table pointers are stored and later used by DCN201 operations.
- Static checks should compare `struct dcn201_dpp` fields with the assumptions of reused DCN10/DCN20 helper functions.
- Integration tests should focus on places where DCN201 behavior diverges from pure DCN20 despite this header reusing DCN20 register metadata.
