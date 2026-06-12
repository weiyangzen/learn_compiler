# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce110/dce110_clk_mgr.c

## Purpose
`dce110_clk_mgr.c` specializes the base DCE clock manager for DCE11-class hardware. It defines DCE11 clock caps, display configuration reporting to powerplay, minimum vblank calculation, and DCE11 clock update behavior.

## Important APIs/Data Structures
Exports include `dce110_get_min_vblank_time_us`, `dce110_fill_display_configs`, `dce11_pplib_apply_display_requirements`, and `dce110_clk_mgr_construct`. Local data includes DCE11 register tables and `dce110_max_clks_by_state`. The clock-manager function table provides `get_dp_ref_clk_frequency` and `update_clocks`.

## Control Flow
`determine_sclk_from_bounding_box` picks the first available SCLK level satisfying the required clock or asserts and returns the highest level. `dce110_get_min_vblank_time_us` scans streams for the shortest vblank. `dce110_fill_display_configs` builds per-display powerplay records from active streams and pipe contexts. `dce11_pplib_apply_display_requirements` fills memory/engine/deep-sleep clock requirements and applies them when changed. `dce11_update_clocks` applies power-level changes, adds a 15% display-clock workaround when DFS bypass is inactive, sets the clock when needed, and updates powerplay display requirements.

## Dependencies
The file includes `core_types.h`, `clk_mgr_internal.h`, DCE11 register definitions, `dce110_clk_mgr.h`, and base `dce_clk_mgr.h`. It depends on powerplay helpers, bandwidth context fields, resource-pool timing generator data, link encoder/link settings, and ASIC memory type information.

## Integration Points
`clk_mgr.c` constructs this manager for CZ-family ASICs. DCE112 and DCE120 code reuse `dce11_pplib_apply_display_requirements` and DCE11 display configuration helpers. The clock update path feeds powerplay display requirements during mode changes.

## Risks
The display configuration builder assumes a pipe context exists for each active stream and uses assertions rather than graceful fallback. Vblank time math depends on valid timing totals and pixel clocks. The 15% display-clock workaround can over-request clocks and must remain coordinated with validation.

## Test/Build Signals
Build coverage comes from DCE110 manager compilation. Runtime validation should include active/inactive streams, multi-display powerplay updates, memory type differences, DFS bypass and non-bypass clock updates, and minimum vblank reporting.
