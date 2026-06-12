# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp.h

## Purpose
This header defines the DCN4.01 DPP register/field contract, object layout, scaler mode enum, and public APIs. It extends DCN3 register coverage with DCN4.01 cursor matrix, EASF, iSHARP, SPL scaler, and memory-power fields.

## Important APIs and Data Structures
- `TO_DCN401_DPP` converts base DPP pointers to `struct dcn401_dpp`.
- `DPP_REG_LIST_SH_MASK_DCN401_COMMON`, `DPP_REG_FIELD_LIST_DCN401`, and `DPP_REG_VARIABLE_LIST_DCN401` enumerate the register fields and address slots used by DCN4.01 implementation files.
- `struct dcn401_dpp_registers`, `struct dcn401_dpp_shift`, and `struct dcn401_dpp_mask` hold register metadata.
- `struct dcn401_dpp` embeds `struct dpp`, register metadata, cached luma/chroma filter pointers, scaler data cache, and LUT-related state.
- `enum dcn401_dscl_mode_sel` defines 444, 420 luma/chroma bypass, and full DSCL bypass modes.
- Declared APIs cover construction, scaler programming, setup, cursor attributes/position/optional attributes, LB partition calculations, state read, and cursor matrix programming.

## Control Flow
- Generated register tables are built from this header's macros and supplied to `dpp401_construct`.
- Implementation files use the register, shift, and mask structures through `REG`/`FN` macros to program CNVC, CM, cursor, DSCL, EASF, and iSHARP blocks.
- Cached scaler/filter state in `struct dcn401_dpp` lets scaler programming skip redundant writes or do narrow updates when only iSHARP sharpness changes.

## Dependencies
- Includes `dcn20/dcn20_dpp.h`, `dcn30/dcn30_dpp.h`, and `dcn32/dcn32_dpp.h`.
- Depends on generated DCN4.01 register names for all fields listed in the macros.
- Uses common scaler, SPL, cursor, color, and DC context structures from AMD DC headers.

## Integration Points
- Used by `dcn401_dpp.c`, `dcn401_dpp_cm.c`, `dcn401_dpp_dscl.c`, and DCN4.2 code that includes or derives from DCN4.01 DPP behavior.
- The public prototypes are the boundary consumed by resource construction and generic DPP vtables.
- DSCL mode enum values must match hardware programming values used by `SCL_MODE.DSCL_MODE`.

## Risks
- This header has a very broad macro surface; missing a register field causes compile failures, while wrong field ordering can cause bad hardware writes.
- `struct dcn401_dpp` caches an entire `struct scaler_data`; any non-deterministic padding or uninitialized fields can affect `memcmp` skip logic in the scaler implementation.
- DCN4.2 has its own related register list; assuming the two are identical can miss histogram or split alpha-LUT differences.
- The amount of register-field duplication increases the risk of stale or repeated fields.

## Test and Build Signals
- Primary signal is compilation of all DCN4.01 DPP implementation files and generated resource tables.
- Runtime validation should focus on scaler mode selection, EASF/iSHARP programming, cursor matrix bypass, alpha LUT registers, and line-buffer partition limits.
- Static review should inspect macro-field additions against generated hardware headers.
