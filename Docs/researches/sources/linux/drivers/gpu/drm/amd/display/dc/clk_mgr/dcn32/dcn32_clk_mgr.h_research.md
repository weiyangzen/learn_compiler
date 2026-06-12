# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.h

## Purpose
This header declares the public DCN32 clock-manager entry points shared with ASIC resource setup and other clock-manager code.

## Important APIs/Data Structures
- `dcn32_init_clocks()` initializes clock state and clock tables from SMU/DPM.
- `dcn32_clk_mgr_construct()` initializes a `struct clk_mgr_internal` for DCN32 with context, SMU callbacks, and DCCG.
- `dcn32_update_clocks_update_dpp_dto()` is exported so related clock managers can reuse DCN32 DPP DTO programming.
- `dcn32_clk_mgr_destroy()` releases DCN32 clock-manager allocations.

## Control Flow
The header has no executable flow. The implementation assigns these functions into `clk_mgr_funcs` and also exposes the DPP DTO helper for cross-generation reuse.

## Dependencies
The declarations reference `struct clk_mgr`, `struct clk_mgr_internal`, `struct dc_context`, `struct pp_smu_funcs`, `struct dccg`, and `struct dc_state`, which are supplied by surrounding clock-manager/core includes in users of this header.

## Integration Points
ASIC initialization uses `dcn32_clk_mgr_construct()` to install DCN32 callbacks. Later display updates can call the exported DPP DTO helper directly, including from newer generations that retain the same DCCG programming model.

## Risks
The header relies on users including the appropriate core type definitions before use. Since it exposes only a subset of helpers, non-exported DCN32 internals should remain private to avoid coupling to transition sequencing details.

## Test/Build Signals
Build success validates prototypes against implementation users. Runtime signals are successful construction/destruction, clock initialization from SMU, and correct per-DPP DTO programming when the exported helper is reused.
