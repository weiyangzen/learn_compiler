# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_dpmm/dml2_dpmm_dcn4.c

## Purpose
`dml2_dpmm_dcn4.c` maps core DML2 mode-support results to SoC DPM clock programming and DCHUB watermark registers for DCN3/DCN4/DCN42-style projects.

## Important APIs/Data Structures
- Exported APIs are `dpmm_dcn3_map_mode_to_soc_dpm()`, `dpmm_dcn4_map_mode_to_soc_dpm()`, `dpmm_dcn4_map_watermarks()`, and `dpmm_dcn42_map_watermarks()`.
- Internal clock helpers compute UCLK from DRAM bandwidth, latency minimums from MCG min-clock tables, DFS/non-DFS clock rounding, and DPM-table mapping.
- `struct dml2_dpmm_map_mode_to_soc_dpm_params_in_out` carries display config metadata, core results, SOC/IP data, min clock tables, and output programming.
- Watermark mapping reads `core->clean_me_up.mode_lib.mp.Watermark` and writes `programming->global_regs`.

## Control Flow
The common `map_mode_to_soc_dpm()` path computes active, SVP-prefetch, and idle minimum UCLK/FCLK/DCFCLK; boosts active clocks to satisfy SVP prefetch requirements; computes DISPCLK/DPPREFCLK/DTBREFCLK; rounds to DFS or non-DFS granularity; maps clocks to DPM tables; and initializes p-state support to false. DCN3 then tries vblank, vactive/vblank, and FAMS p-state support before clamping unsupported clocks. DCN4 enables UCLK p-state after successful stage3, evaluates FCLK support, sets stutter/Z8 support, and clamps unsupported clocks. Watermark functions populate two sets for DCN4 and four sets for DCN42.

## Dependencies
The file includes `dml2_dpmm_dcn4.h`, internal shared types, top-level DML types, and float math helpers. It depends on MCG min clock tables, SOC QoS derate tables, core mode-support result fields, and DCHUB register definitions.

## Integration Points
DPMM factory dispatches supported project IDs to these functions. Outputs feed display programming clock requests, p-state capability flags, per-plane DPP clocks, per-stream clock minima, and global watermark registers.

## Risks
- Many calculations divide by clock table, bus width, derate, and VCO values; invalid zero values can cause failures outside the guarded empty clock table case.
- `round_up_and_copy_to_next_dpm()` contains an explicit guard for empty clock tables, highlighting prior risk around tied-off clocks such as DTBCLK.
- `get_displays_with_fams_mask()` checks `plane_descriptors->overrides` without indexing by `i`, which is a suspicious pattern for multi-plane configs.
- Clamp helpers assume UCLK/FCLK tables have at least one entry.
- Clock rounding success from `add_margin_and_round_to_dfs_grainularity()` is not checked by `map_mode_to_soc_dpm()`.

## Test/Build Signals
Key validation includes fine/coarse DPM tables, empty optional DTB/DSC/PHY tables, stage3 success/failure, multi-stream p-state masks, no-DFS and DFS rounding, and DCN42 four-watermark-set programming. Build signals include successful linkage through `dml2_dpmm_dcn4.h` and project dispatch in the factory.
