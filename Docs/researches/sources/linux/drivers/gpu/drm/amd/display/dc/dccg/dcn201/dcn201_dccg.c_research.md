# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn201/dcn201_dccg.c

## Purpose

`dcn201_dccg.c` provides the DCN201 DCCG constructor and function table. It mostly reuses DCN20 behavior but overrides DPP DTO updates because VBIOS handles that programming on this generation.

## Important APIs/Data Structures

- `dccg201_update_dpp_dto()` is a no-op with an explicit `vbios handles it` comment.
- `dccg201_funcs` reuses DCN20 functions for reference frequency, FIFO override, OTG add/drop pixel, init, refclk setup, clock gating, memory low power, and S0i3 marker check.
- `dccg201_create()` allocates `struct dcn_dccg`, installs `dccg201_funcs`, and stores register, shift, and mask tables.

## Control Flow

Construction mirrors `dccg2_create()`: allocate zeroed memory, validate allocation, assign context and function table, attach register metadata, and return the base object. At runtime, DTO update calls intentionally do nothing, while all other operations dispatch to DCN20 helpers.

## Dependencies

The file includes `dcn201_dccg.h`, `dcn20/dcn20_dccg.h`, `reg_helper.h`, and `core_types.h`. It depends on DCN20 shared object layout and helper functions.

## Integration Points

Resource construction for DCN201 uses `dccg201_create()` so that generic DCCG callers can use the common `struct dccg_funcs` interface while preserving the VBIOS-owned DTO behavior.

## Risks

- If future DCN201 flows require driver-owned DTO updates, the current no-op will silently leave clocks unchanged.
- Reused DCN20 init constants and power controls must be valid for DCN201 register tables.
- Allocation failure returns null after `BREAK_TO_DEBUGGER()`, so callers must handle constructor failure.

## Test/Build Signals

Build signals include linking against DCN20 helper symbols. Runtime signals include successful mode programming without driver DTO writes on DCN201, correct clock/power helper behavior, and no unresolved calls through the function table.
