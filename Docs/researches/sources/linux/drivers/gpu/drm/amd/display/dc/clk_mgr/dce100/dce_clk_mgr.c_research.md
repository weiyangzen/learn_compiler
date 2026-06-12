# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.c

## Purpose
`dce_clk_mgr.c` implements the base DCE clock-manager logic for DCE6/DCE8/DCE10-era hardware. It provides shared DP reference clock calculation, spread-spectrum adjustment, required power-state selection, display clock programming through BIOS, and common construction.

## Important APIs/Data Structures
Exports include `dentist_get_divider_from_did`, `dce_adjust_dp_ref_freq_for_ss`, `dce_get_dp_ref_freq_khz`, `dce12_get_dp_ref_freq_khz`, `dce_get_max_pixel_clock_for_all_paths`, `dce_get_required_clocks_state`, `dce_set_clock`, `dce_clock_read_ss_info`, and `dce_clk_mgr_construct`. Important structures include `clk_mgr_internal`, `clk_mgr_registers`, `clk_mgr_shift`, `clk_mgr_mask`, `state_dependent_clocks`, `dc_state`, `pipe_ctx`, and BIOS clock parameter structs.

## Control Flow
DP reference clock calculation reads DENTIST divider registers or uses BIOS/display-clock defaults for DCE6, then applies spread-spectrum correction. Required clock state scans from maximum supported power state downward until display and pixel-clock limits are satisfied. `dce_set_clock` prepares BIOS pixel-clock parameters, handles DFS bypass and DCE6 PLL differences, calls `program_display_engine_pll`, updates DMCU PSR wait loops, and returns the actual clock. Construction seeds generation-specific clock caps, register tables, power-state limits, dentist VCO information, DFS bypass support, and spread-spectrum state.

## Dependencies
The file includes `dccg.h`, `clk_mgr_internal.h`, `dce_clk_mgr.h`, DCE110/DCE112 headers, `reg_helper.h`, `dmcu.h`, `core_types.h`, `dal_asic_id.h`, and DCE8 register definitions. It depends on BIOS parser callbacks, powerplay functions, fixed-point helpers, and register access macros.

## Integration Points
DCE110, DCE112, and DCE120 constructors build on this base constructor. The generic factory in `clk_mgr.c` calls it for SI/CI/KV and some VI ASICs. Display validation and commit flows call its `clk_mgr_funcs` to update clocks and fetch DP reference frequency.

## Risks
Clock unit conversions, DENTIST divider math, and spread-spectrum correction directly affect link timing. BIOS data may be absent or invalid, causing fallback dentist VCO values. `dce_get_required_clocks_state` can return invalid if requested display clock exceeds known caps. Register access assumes DCE register layouts compatible with DCE8/DCE100 definitions.

## Test/Build Signals
Build coverage comes from compiling DCE clock-manager support. Runtime validation should cover DP reference clock reads, spread-spectrum enabled/disabled BIOS entries, DFS bypass, display clock changes, DMCU PSR wait-loop updates, and powerplay requirement updates.
