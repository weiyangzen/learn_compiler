# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn35/dcn35_mmhubbub.h

## Purpose
Defines DCN3.5 MMHUBBUB register extensions for clock control and declares construction and fine-grain clock-gating helpers.

## Important APIs/Data Structures
- `MCIF_WB_REG_VARIABLE_LIST_DCN3_5` extends DCN3.0 register variables with `MMHUBBUB_CLOCK_CNTL`.
- `MCIF_WB_COMMON_MASK_SH_LIST_DCN3_5()` extends DCN32 field mappings with clock-gating fields.
- `MCIF_WB_REG_FIELD_LIST_DCN3_5()` defines DCN3.5 shift/mask field structure contents.
- `struct dcn35_mmhubbub_registers`, `struct dcn35_mmhubbub_mask`, and `struct dcn35_mmhubbub_shift`.
- `dcn35_mmhubbub_construct()` and `dcn35_mmhubbub_set_fgcg()`.

## Control Flow
The header has no executable flow. It supplies type and macro definitions consumed by the DCN3.5 implementation and resource tables.

## Dependencies
- Includes `mcif_wb.h` and `dcn32/dcn32_mmhubbub.h`.
- Depends on inherited DCN3.0/DCN3.2 register-list macros.

## Integration Points
- Allows DCN3.5 to reuse DCN32 MMHUBBUB programming while adding clock-control fields.
- Used by generation-specific resource construction and power/clock-management code.

## Risks
- Extending inherited macros requires exact field ordering and type compatibility.
- Clock-control fields are hardware-specific; wrong mask/shift data can affect display clock gating.

## Test/Build Signals
- Compile-time macro expansion and register table initialization validate the definitions.
- Runtime checks should include MCIF writeback plus FGCg enable/disable behavior on DCN3.5 hardware.
