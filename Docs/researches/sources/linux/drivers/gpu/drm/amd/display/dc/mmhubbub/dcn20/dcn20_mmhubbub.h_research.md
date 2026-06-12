# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn20/dcn20_mmhubbub.h

## Purpose
Defines the DCN2.0 MMHUBBUB register, mask, shift, and object structures plus exported MCIF writeback helper declarations.

## Important APIs/Data Structures
- `TO_DCN20_MMHUBBUB()` casts a base `mcif_wb` to `struct dcn20_mmhubbub`.
- `MCIF_WB_COMMON_REG_LIST_DCN2_0`, `MCIF_WB_COMMON_MASK_SH_LIST_DCN2_0`, `MCIF_WB_REG_FIELD_LIST_DCN2_0`, and `MCIF_WB_REG_VARIABLE_LIST_DCN2_0` enumerate register and field tables.
- `struct dcn20_mmhubbub_registers`, `struct dcn20_mmhubbub_mask`, `struct dcn20_mmhubbub_shift`, and `struct dcn20_mmhubbub`.
- Declarations for enable/disable, IRQ config, frame dump, and constructor functions.

## Control Flow
The header has no runtime flow. Its macros expand into generation-specific register tables used by resource construction and register helper calls.

## Dependencies
- Includes `mcif_wb.h`.
- Depends on register macros such as `SRI2()` and field macros such as `SF()` from the broader AMD DC register infrastructure.

## Integration Points
- Included by DCN20 MMHUBBUB implementation and later-generation headers that reuse or extend DCN20 field lists.
- Provides the ABI between resource initialization code and MCIF writeback implementation functions.

## Risks
- Register-list macro ordering must match the generated register tables expected by callers.
- Any missing field in mask/shift lists can cause runtime register writes to target incorrect bits.
- Later generation reuse can hide subtle register layout differences.

## Test/Build Signals
- Compile-time macro expansion and type checking are the main build signals.
- Runtime validation comes from MCIF writeback register programming on DCN2.0-class hardware.
