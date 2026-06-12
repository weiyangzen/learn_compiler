# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce112/dce112_clk_mgr.c

## Purpose
`dce112_clk_mgr.c` specializes clock management for DCE11.2/Polaris-class hardware. It programs display and DP reference clocks through the BIOS `set_dce_clock` command and defines DCE112 clock caps and update behavior.

## Important APIs/Data Structures
Exports include `dce112_set_clock`, `dce112_set_dispclk`, `dce112_set_dprefclk`, and `dce112_clk_mgr_construct`. Key structures include `bp_set_dce_clock_parameters`, `clk_mgr_internal`, DCE112 register tables, and `dce112_max_clks_by_state`.

## Control Flow
`dce112_set_clock` clamps the requested display clock to a dentist VCO-derived minimum, programs display clock with `DCECLOCK_TYPE_DISPLAY_CLOCK`, then asks BIOS to program DPREFCLK with target zero so VBIOS selects the frequency. It updates DMCU PSR wait loops and caches the DFS bypass display clock. `dce112_set_dispclk` programs only display clock, while `dce112_set_dprefclk` programs only DPREFCLK and returns the resulting target frequency. `dce112_update_clocks` computes a patched display clock, applies power-level changes, sets clock when needed, and applies DCE11 display requirements.

## Dependencies
The file includes `core_types.h`, `clk_mgr_internal.h`, DCE11.2 register definitions, base DCE clock manager, DCE110 helpers, its own header, and `dal_asic_id.h`. It depends on BIOS `set_dce_clock`, DMCU PSR functions, powerplay functions, and ASIC revision checks for Vega20 DPREFCLK behavior.

## Integration Points
`clk_mgr.c` constructs this manager for Polaris and related VI/VEGAM ASICs. DCE120 reuses `dce112_set_clock` for display-clock programming. BIOS command-table support must provide `set_dce_clock` for this manager to function.

## Risks
The display clock minimum divisor differs from base DCE (`/62`), and incorrect VCO data affects all requested clocks. DPREFCLK programming relies on VBIOS choosing a frequency when target is zero. Vega20 special-casing changes genlock source behavior and must stay aligned with ASIC revision macros.

## Test/Build Signals
Build coverage comes from DCE112 manager compilation and linkage to BIOS clock commands. Runtime validation should exercise display clock changes, DPREFCLK programming, DMCU PSR wait updates, DFS bypass cache behavior, and Vega20/non-Vega20 genlock handling.
