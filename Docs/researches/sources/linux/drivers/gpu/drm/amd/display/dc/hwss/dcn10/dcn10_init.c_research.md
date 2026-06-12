# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_init.c

## Purpose
This file constructs the DCN1.0 hardware sequencer by assigning concrete DCN10/DCE110/DCN20 helper functions into the public `dc->hwss` table and the private `dc->hwseq->funcs` table. It is the binding layer between generic Display Core sequencing calls and the DCN10 implementation.

## Important APIs/Data Structures
The important objects are `static const struct hw_sequencer_funcs dcn10_funcs`, `static const struct hwseq_private_funcs dcn10_private_funcs`, and `dcn10_hw_sequencer_construct(struct dc *dc)`. `dcn10_funcs` maps public operations such as `init_hw`, `apply_ctx_to_hw`, `program_front_end_for_ctx`, `post_unlock_program_front_end`, plane address updates, DCHUB updates, output CSC, stream/audio/link operations, bandwidth control, cursor operations, clocks, backlight, debug logging, DCC status, and visual confirm. `dcn10_private_funcs` maps private operations such as pipe init, pipe programming, MPCC update, transfer functions, power down, blank pixel data, stream timing, power gating, and pstate verification.

## Control Flow
There is no dynamic control flow beyond construction. When `dcn10_hw_sequencer_construct()` is called, it copies `dcn10_funcs` into `dc->hwss` and `dcn10_private_funcs` into `dc->hwseq->funcs`. Later commit/init paths dispatch through those tables. One notable binding is `program_front_end_for_ctx = dcn20_program_front_end_for_ctx`, so the DCN10 table deliberately reuses the DCN20 front-end programming orchestration while retaining many DCN10 lower-level functions.

## Dependencies
The file includes `hw_sequencer_private.h`, DCE110 hardware sequence declarations, DCN10 declarations, and DCN20 declarations. It depends on those headers for function prototypes and for the layout of the public/private sequencer function tables.

## Integration Points
Resource construction or ASIC-specific DC initialization calls this constructor to install the sequencer for DCN10-class hardware. Generic Display Core code then calls through `dc->hwss`, while internal sequencing helpers call through `dc->hwseq->funcs`. The table also bridges to DCE110 legacy services for apply-context, stream/audio/link/backlight behavior and to DCN20 for front-end context programming.

## Risks
The file is a high-risk integration map despite being short: an incorrect function-table assignment changes runtime sequencing globally for DCN10. NULL slots are intentional for unsupported features, but callers must guard them. The DCN20 front-end function in a DCN10 table means changes in `dcn20_hwseq.c` can affect DCN10 behavior and must preserve compatibility with DCN10 private hooks.

## Test/Build Signals
Build signals are type-correct function-table initialization and successful linkage of all referenced DCE110/DCN10/DCN20 symbols. Runtime signals include successful DCN10 hardware init, front-end programming, stream enable/disable, plane updates, bandwidth changes, cursor updates, and graceful no-op behavior for unsupported NULL private hooks such as stream gating and DSC power gating.
