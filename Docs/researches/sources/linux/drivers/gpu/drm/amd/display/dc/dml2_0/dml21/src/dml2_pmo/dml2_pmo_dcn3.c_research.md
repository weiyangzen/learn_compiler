# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_pmo/dml2_pmo_dcn3.c

## Purpose
`dml2_pmo_dcn3.c` implements DCN3-style policy optimization for DML2: Vmin optimization through dynamic ODM, DCC/mcache optimization through additional pipes, and p-state support search through reserved vblank time and latency-index candidates.

## Important APIs/Data Structures
- Exported APIs include `pmo_dcn3_initialize()`, `pmo_dcn3_optimize_dcc_mcache()`, `pmo_dcn3_init_for_vmin()`, `pmo_dcn3_test_for_vmin()`, `pmo_dcn3_optimize_for_vmin()`, `pmo_dcn3_init_for_pstate_support()`, `pmo_dcn3_test_for_pstate_support()`, and `pmo_dcn3_optimize_for_pstate_support()`.
- Uses `struct dml2_pmo_instance` for SOC/IP pointers, limits, options, MCG table size, and scratch state.
- Scratch fields under `pmo->scratch.pmo_dcn3` hold reserved-time candidates, current candidate indices, latency index bounds, and stream masks.
- Works on `struct display_configuation_with_meta`, `struct dml2_display_cfg`, and `struct dml2_core_mode_support_result`.

## Control Flow
Initialization stores SOC/IP/options and sets MPC/ODM limits. Vmin initialization marks unoptimizable streams based on disabled dynamic ODM, MPC combine use, SVP restrictions, horizontal timing divisibility, and non-DP encoders. Vmin optimization selects the stream with highest per-ODM pixel load and increases ODM combine while checking timing and DSC-slice divisibility. DCC/mcache optimization counts free pipes and either increases MPC combine for failing planes or increases ODM combine for single-stream ODM cases. P-state initialization builds per-stream reserved-vblank candidates from existing reservations and optional FCLK/UCLK/stutter blackout requirements, sorts/deduplicates them, and initializes a search state. P-state optimization advances latency index after failures, then iterates candidate combinations, writes the selected min latency index, and updates plane reserved vblank times.

## Dependencies
Includes `dml2_pmo_factory.h` and `dml2_pmo_dcn3.h`. It relies on `swap`, `memcpy`, `memcmp`, DML2 timing/encoder/ODM/p-state enums, SOC power management parameters, and PMO options.

## Integration Points
The PMO factory and possibly DCN4-family PMO variants use these callbacks for baseline optimization. Core mode support provides feedback consumed by these routines, and optimized configs are re-evaluated by the DML2 pipeline.

## Risks
- Several loops index fixed-size arrays by stream/plane count and assume counts fit DML2 limits.
- `is_dp_encoder()` treats `dml2_none` as DP-capable, which may be intentional for virtual/no-output paths but is worth preserving deliberately.
- `is_h_timing_divisible_by()` checks `h_blank_start` twice and does not separately check hsync start beyond the comment.
- Candidate search can be sensitive to exact double comparisons during duplicate removal.
- Single-stream ODM DCC/mcache path uses plane index when updating `stream_descriptors[i]`, which is safe only when plane and stream indexing align.

## Test/Build Signals
Tests should cover dynamic ODM disabled options, multi-stream restrictions, timing divisibility by 2/4, DSC slice divisibility for 3:1/4:1 ODM, no-free-pipe DCC failures, candidate sorting/deduplication, and p-state search progression after failures. Build signals include matching declarations in `dml2_pmo_dcn3.h`.
