# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_rq_dlg_calc_314.c

## Purpose
This file implements the DCN 3.1.4 DML calculations that turn validated pipe source, scaling, timing, tiling, VM, cursor, and watermark inputs into RQ, DLG, and TTU register payloads. It is hardware-formula code: much of the behavior is fixed-point conversion, upper-bound geometry, and register field range enforcement.

## Important APIs/Data Structures
- Public entry points are `dml314_rq_dlg_get_rq_reg()` and `dml314_rq_dlg_get_dlg_reg()`.
- Main inputs are `struct display_mode_lib`, `display_pipe_params_st`, and compacted `display_e2e_pipe_params_st` arrays.
- Main outputs are `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st`.
- Intermediate structures include `display_rq_params_st`, `display_data_rq_sizing_params_st`, `display_data_rq_dlg_params_st`, `display_data_rq_misc_params_st`, and `display_dlg_sys_params_st`.
- Helper decisions are driven by `source_format_class`, `dm_swizzle_mode`, `source_macro_tile_size`, scan direction, ODM combine mode, cursor bpp, host VM, GPU VM page size, and IP/SOC fields in `mode_lib`.

## Control Flow
- `dml314_rq_dlg_get_rq_reg()` zeroes the output, computes full RQ parameters with `dml_rq_dlg_get_rq_params()`, then encodes them into hardware fields through `extract_rq_regs()`.
- `dml_rq_dlg_get_rq_params()` identifies dual-plane formats, computes luma and optional chroma/alpha surface parameters, then calls `handle_det_buf_split()` to decide stored swath bytes and swath heights based on detile-buffer capacity.
- `get_surf_rq_param()` chooses chunk, meta chunk, MPTE group, and ODM-adjusted viewport inputs before delegating to `get_meta_and_pte_attr()`.
- `get_meta_and_pte_attr()` derives 256-byte block dimensions, swath width, full swath bytes, meta row/chunk counts, VM page dimensions, dPTE request shape, dPTE row height, bytes per row, and dPTE group counts.
- `dml314_rq_dlg_get_dlg_reg()` first gathers system watermark inputs, recomputes RQ information for the selected pipe, then calls `dml_rq_dlg_get_dlg_params()`.
- `dml_rq_dlg_get_dlg_params()` computes OTG timing fields, prefetch and active delivery timing, VM/PTE/meta row service times, cursor TTU, QoS fields, and fixed-point register encodings. Many values are read back from VBA getter helpers for consistency with DML validation.

## Dependencies
- Includes `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, and `display_rq_dlg_calc_314.h`.
- Uses shared math/utility helpers such as `dml_log2`, `dml_floor`, `dml_ceil`, `dml_pow`, `dml_min`, `dml_round_to_multiple`, `ASSERT()`, and DML diagnostic printers.
- Uses DLG/VBA getter helpers for watermarks, urgent latency, deepsleep DCFCLK, immediate flip bandwidth, scaler positions, prefetch ratios, VM group timing, PTE/meta timing, cursor timing, and calculated startup/update offsets.
- Reads hardware limits from `mode_lib->ip` and `mode_lib->soc`, including DET buffer size, PTE buffers, VM page size, clock and latency values, and DCC/metadata sizing.

## Integration Points
- Called by the DCN 3.1.4 display programming path after DML has populated valid pipe arrays and selected clock state.
- RQ register output programs luma/chroma request chunking, PTE/meta group sizes, swath heights, expansion modes, and detile-buffer plane base.
- DLG/TTU output programs prefetch, active delivery, vblank timing, VM/PTE/meta request cadence, cursor delivery, and QoS watermarks.
- The implementation relies on compacted DML pipe indices matching the caller's DC pipe mapping, especially in ODM combine and split-pipe configurations.

## Risks
- The calculations assume valid, nonzero pitches, dimensions, request counts, and power-of-two geometry; invalid inputs can lead to bad shifts, logs, divisions, or register encodings.
- Dual-plane formats, RGBE alpha, 4:2:0 10 bpc packing, vertical scan, host VM, linear surfaces, ODM combine, and cursor width selection are high-risk branches.
- The implementation contains assert and clamp paths for narrow register fields, including reference-cycle fields, prefetch budgets, row timing, and VM request timing.
- Some public policy booleans passed to the DLG API are currently cast unused in the internal calculation, so behavior depends mostly on precomputed VBA state rather than those flags.
- The detile-buffer split can fall back to 128-byte request behavior and changes swath height; small formula changes can create visible underflow or bandwidth regressions.

## Test/Build Signals
- Build signal: successful compilation and linkage of the DCN 3.1.4 DML RQ/DLG object with its helper headers and VBA getter functions.
- Runtime signal: `DML_DLG` debug prints and register dump helpers should show range-valid, nonzero outputs for supported modes.
- Assertion signal: failures around cursor width, prefetch size, `refcyc` field limits, `dst_y` budgets, or row timing indicate either invalid DML inputs or formula drift.
- Scenario coverage should include RGB and dual-plane surfaces, tiled and linear modes, horizontal and vertical scan, host VM, ODM combine, interlaced timings, immediate flip, cursor-enabled pipes, and high-scaling/prefetch cases.
