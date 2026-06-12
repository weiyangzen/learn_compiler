# Research: sources/linux/drivers/gpu/drm/amd/display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h

## Purpose
Defines DCN3.2 MMHUBBUB register and field macro lists and declares the DCN32 constructor.

## Important APIs/Data Structures
- `MCIF_WB_COMMON_REG_LIST_DCN32(inst)` lists MCIF_WB and MMHUBBUB registers, including warmup registers.
- `MCIF_WB_COMMON_MASK_SH_LIST_DCN32(mask_sh)` lists field mappings for buffer status, addresses, watermarks, QoS, security, and warmup control.
- `dcn32_mmhubbub_construct()` creates a DCN32 MCIF writeback object using `struct dcn30_mmhubbub` storage.

## Control Flow
The header is macro and declaration only. It expands register and mask/shift field lists used by generated register tables and resource construction.

## Dependencies
- Includes `dcn20/dcn20_mmhubbub.h` and `dcn30/dcn30_mmhubbub.h`.
- Relies on AMD DC register macros such as `SRI2()` and `SF()`.

## Integration Points
- Extends earlier MMHUBBUB definitions for DCN3.2-specific writeback and warmup support.
- Consumed by `dcn32_mmhubbub.c` and resource code that instantiates DCN3.2 MCIF writeback blocks.

## Risks
- Very large macro lists are error-prone; a wrong field mapping can silently program the wrong hardware bit.
- Reusing `dcn30_mmhubbub` structures assumes DCN3.2 layout remains compatible enough for the base object.

## Test/Build Signals
- Compile-time macro expansion and generated register-table consistency are key build signals.
- Runtime validation depends on DCN3.2 writeback and warmup behavior.
