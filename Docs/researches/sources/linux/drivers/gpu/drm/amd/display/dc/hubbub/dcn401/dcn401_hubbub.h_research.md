# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.h

## Purpose
This header defines DCN4.01 Hubbub constants, mask/shift coverage, and public APIs. It exposes DCN4.01 support for two-set watermarks, addr3 DCC, segment-based DET/COMPBUF operations, and DML2 arbiter programming.

## Important APIs/Data Structures
- Constants: `DCN4_01_CRB_SIZE_KB` is 1344, `DCN4_01_DEFAULT_DET_SIZE` is 320, and `DCN4_01_CRB_SEGMENT_SIZE_KB` is 64.
- `HUBBUB_MASK_SH_LIST_DCN4_01(mask_sh)` maps DCN4.01 fields for global timer, soft reset, watermark change, DRAM state, arbiter thresholds, A/B urgency/stutter watermarks, alternate stutter watermarks, VM apertures/faults, DET/COMPBUF, USR, UCLK/FCLK pstate, MALL fractional urgency, request rate, clock/SDPIF/memory power, timeout detection, ROB status, hardware debug, and cstate swath check.
- Declares DCN4.01 watermark programming APIs, addr3 DCC swizzle/pixel-format helpers, block/request-size helpers, DCC capability, arbiter programming, constructor, segment programming, DET wait, and CRB init.

## Control Flow
No runtime logic is present. The macro is expanded into register metadata, while prototypes expose the implementation to the resource layer and to later generation code that reuses DCN401 helpers.

## Dependencies
- Includes `dcn32/dcn32_hubbub.h` for shared Hubbub types and reused DCN32 helper declarations.
- Uses `struct dml2_display_arb_regs`, `struct dc_dcc_surface_param`, and DCC/format enums through included display core headers.

## Integration Points
- DCN42 reuses several DCN401 segment and CRB helpers.
- The `program_arbiter` API is the bridge between DML2 display arbiter calculations and Hubbub register programming.
- Addr3 DCC callbacks are wired into the DCN4.01 `struct hubbub_funcs` implementation.

## Risks
- The mask list is not a simple superset of DCN32; it redefines DCN4.01-specific two-set and alternate watermark fields, so careless inheritance can misprogram DCN4.2 or DCN3.x hardware.
- Timeout/ROB/debug fields are sensitive diagnostic/control bits and should not be treated as ordinary watermarks.
- Segment APIs assume callers pass segment counts, unlike DCN32/35 APIs that accept KB sizes.

## Test/Build Signals
- Compile-time macro expansion should catch missing register symbols and field masks.
- Runtime signals include DCC capability on addr3 formats, DML2 arbiter programming, DET update waits, COMPBUF sizing, and timeout/ROB status visibility.
