# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn301/dcn301_fpu.h

## Purpose
This header declares the external DCN 3.01 FPU-facing DML helpers for SoC bounding-box initialization, bandwidth bounding-box updates, SMU watermark range construction, and watermark/DLG calculation.

## Important APIs/Data Structures
- `dcn301_fpu_init_soc_bounding_box(struct bp_soc_bb_info bb_info)` applies BIOS latency data.
- `dcn301_fpu_update_bw_bounding_box(struct dc *dc, struct clk_bw_params *bw_params)` rebuilds DML SoC clock limits from clock-manager data.
- `dcn301_fpu_set_wm_ranges()` writes one reader watermark range from loaded bounding-box clock limits.
- `dcn301_fpu_calculate_wm_and_dlg()` computes watermarks and DLG data for a DC state and compacted DML pipe array.

## Control Flow
The header has no executable flow. It defines the callable surface that non-FPU resource code uses once it has entered an FPU-safe region.

## Dependencies
- Relies on surrounding includes for `struct dc`, `struct dc_state`, `struct clk_bw_params`, `struct bp_soc_bb_info`, `struct pp_smu_wm_range_sets`, `struct _vcs_dpi_soc_bounding_box_st`, and `display_e2e_pipe_params_st`.
- Matches implementations in `dcn301_fpu.c`, which use `dc_assert_fp_enabled()`.

## Integration Points
- Used by DCN 3.01 display resource code to route bandwidth validation and watermark setup through the FPU-safe implementation file.
- Exposes SMU watermark range filling alongside DML setup, reflecting that DCN 3.01 clock/power coordination shares the same bounding-box data.

## Risks
- The header does not include the types it references, so include ordering in callers is significant.
- Callers must ensure FPU access is enabled before invoking these APIs; the prototypes alone do not communicate that constraint except through naming.
- `dcn301_fpu_calculate_wm_and_dlg()` accepts `pipe_cnt` and `vlevel_req` separately from the pipe array, so caller consistency is required.

## Test/Build Signals
- Compile coverage should include all callers that include this header without relying on accidental transitive declarations.
- Link coverage verifies that each prototype is provided by `dcn301_fpu.c`.
- Runtime validation should include the FPU assertion path and a representative DCN 3.01 bandwidth calculation sequence.
