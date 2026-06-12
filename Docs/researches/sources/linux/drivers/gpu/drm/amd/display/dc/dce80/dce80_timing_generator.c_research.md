# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.c

## Purpose
This file adapts the DCE 11 timing generator implementation for DCE 8.0 display controllers. It supplies DCE8-specific register offsets, pixel-duration programming, advanced request behavior, and a `timing_generator_funcs` vtable mostly populated by inherited DCE110 helpers.

## Important APIs/Data Structures
The main public API is `dce80_timing_generator_construct()`, which initializes a `struct dce110_timing_generator`. The local `reg_offsets[]` maps controller instances 0 through 5 to CRTC and DCP register offsets. `dce80_tg_funcs` is the integration vtable used by the core timing generator interface.

## Control Flow
Construction fills controller identity, offsets, base context, BIOS pointer, timing limits, and blanking constraints. Timing programming enters through `dce80_timing_generator_program_timing()`: unused DCN-style timing parameters are ignored, `program_pix_dur()` updates DMIF pixel duration unless VBIOS owns timing programming, then the path delegates to `dce110_tg_program_timing()`. Advanced request programming toggles legacy requester mode and prefetch/start-line fields based on vertical sync plus front porch.

## Dependencies
The file depends on DCE8 register headers, `dm_services` register access, `dc_types`, `logger_interface`, `timing_generator.h`, and the DCE110 timing generator implementation.

## Integration Points
Resource construction code creates DCE8 timing generators through `dce80_timing_generator_construct()`. Runtime users call the generic timing generator function table, so most behavior comes from DCE110 while DCE8 overrides timing programming and advanced request control.

## Risks
The instance index is used directly into `reg_offsets[]`, so callers must bound-check instances. `program_pix_dur()` silently skips zero pixel clocks. The advanced request heuristic depends on porch width and can affect underrun behavior if timing inputs are wrong.

## Test/Build Signals
Build coverage comes from compiling this file with DCE8 register definitions and DCE110 symbols available. Runtime signals include successful mode set, moving counters, no DMIF arbitration errors, correct blanking/color behavior, and absence of underflow with short vertical porch modes.
