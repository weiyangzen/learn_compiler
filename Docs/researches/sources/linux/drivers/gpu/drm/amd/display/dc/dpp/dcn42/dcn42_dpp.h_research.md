# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.h

## Purpose
This header defines the DCN4.2 DPP register-field contract, object layout, and constructor. It derives from DCN4.01 concepts while adding CM histogram fields and DCN4.2 register variable lists.

## Important APIs and Data Structures
- `TO_DCN42_DPP` converts a base DPP pointer into `struct dcn42_dpp`.
- `DPP_REG_LIST_SH_MASK_DCN42_COMMON`, `DPP_REG_FIELD_LIST_DCN42`, and `DPP_REG_VARIABLE_LIST_DCN42` enumerate DCN4.2 register fields and address slots.
- `struct dcn42_dpp_registers`, `struct dcn42_dpp_shift`, and `struct dcn42_dpp_mask` carry register metadata for the implementation.
- `struct dcn42_dpp` embeds `struct dpp`, register metadata, cached filter pointers, scaler cache, and LUT/cache fields.
- `dpp42_construct` is the only declared public constructor.

## Control Flow
- Resource code builds generation-specific register metadata from the macros and passes it to `dpp42_construct`.
- The implementation uses the register metadata for CNVC setup, CM histogram access, and reused scaler/cursor operations.
- DCN4.2 histogram fields are exposed through the field list so `dpp42_dpp_cm_hist_control` and `dpp42_dpp_cm_hist_read` can use generic register macros.

## Dependencies
- Includes `dcn401/dcn401_dpp.h`, inheriting DCN4.01 DPP declarations and common scaler/cursor API contracts.
- Depends on generated DCN4.2 register names, especially CM histogram fields and split alpha LUT registers.
- Depends on common DPP, scaler, and color types from the AMD display core.

## Integration Points
- Used by `dcn42_dpp.c` and resource construction for DCN4.2.
- Shares behavior with DCN4.01 scaler and cursor code; field compatibility with those reused functions is important.
- Histogram additions integrate with generic CM histogram function pointers in the DPP vtable.

## Risks
- The register macro is large and duplicates many DCN4.01 fields; omissions or ordering mistakes can compile or run incorrectly depending on the access path.
- The structure is similar but not identical to `struct dcn401_dpp`; reused functions require compatible base/register metadata behavior.
- Histogram fields add another hardware block whose lock/index/data ordering must be preserved.

## Test and Build Signals
- Successful DCN4.2 AMD DC compilation is the primary validation for macro and constructor correctness.
- Runtime validation should include construction, scaler programming through reused DCN4.01 code, CNVC setup, cursor setup, and CM histogram control/read.
- Register-table generation should be checked whenever DCN4.2 field macros change.
