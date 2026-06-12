# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce120/dce120_clk_mgr.h

## Purpose
`dce120_clk_mgr.h` declares constructors for DCE12 and DCE12.1 clock managers.

## Important APIs/Data Structures
It declares `dce120_clk_mgr_construct(struct dc_context *ctx, struct clk_mgr_internal *clk_mgr)` and `dce121_clk_mgr_construct(struct dc_context *ctx, struct clk_mgr_internal *clk_mgr)`.

## Control Flow
The header has no executable logic. The generic factory chooses between these constructors based on AI-family ASIC revision, with Vega20 using the DCE12.1 path.

## Dependencies
It relies on external declarations of `dc_context` and `clk_mgr_internal`. The implementation lives in `dce120_clk_mgr.c`.

## Integration Points
`clk_mgr.c` includes this header for AI-family construction. DCE12.1 construction integrates with DCE120 hardware sequencing to detect XGMI and patch spread-spectrum state.

## Risks
The two constructors have the same signature but different DPREFCLK/XGMI behavior; choosing the wrong one for an ASIC revision changes reference clock reporting and spread-spectrum correction.

## Test/Build Signals
Compilation validates the constructor prototypes. Runtime confidence requires AI-family testing for both normal DCE12 and Vega20/DCE12.1 paths.
