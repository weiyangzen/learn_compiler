# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20.c

## Purpose

This file implements DCN 2.0 request queue and display deadline generator calculations. It converts pipe source, timing, scaling, cursor, watermark, VM, DCC, and clock parameters into request queue register fields (`RQ`) and deadline/time-to-use register fields (`DLG`/`TTU`) for a display pipe.

Like the VBA file, it is marked as hardware-derived "gcc-parseable HW gospel". The code intentionally separates some register-definition-agnostic calculations from register extraction, but it still contains many direct hardware formulas and register field range assumptions.

## Important APIs and Data Structures

- `dml20_rq_dlg_get_rq_reg(struct display_mode_lib *mode_lib, display_rq_regs_st *rq_regs, const display_pipe_params_st *pipe_param)` is the public RQ register calculation entry point. It derives internal request parameters from one pipe source and extracts hardware-facing RQ register values.
- `dml20_rq_dlg_get_dlg_reg(struct display_mode_lib *mode_lib, display_dlg_regs_st *dlg_regs, display_ttu_regs_st *ttu_regs, const display_e2e_pipe_params_st *e2e_pipe_param, const unsigned int num_pipes, const unsigned int pipe_idx, const bool cstate_en, const bool pstate_en, const bool vm_en, const bool ignore_viewport_pos, const bool immediate_flip_support)` is the public DLG/TTU register calculation entry point for one pipe within an end-to-end pipe array.
- `dml20_rq_dlg_get_rq_params()` is the private RQ parameter builder. It computes luma and, for 4:2:0, chroma request sizing/deadline/misc data before splitting DET buffer space.
- `dml20_rq_dlg_get_dlg_params()` is the private DLG/TTU register builder. It consumes end-to-end pipe parameters, per-pipe RQ/DLG parameters, system watermark parameters, and cstate/pstate enables.
- Helper functions include `get_bytes_per_element`, `is_dual_plane`, `get_refcyc_per_delivery`, `get_blk_size_bytes`, `extract_rq_sizing_regs`, `extract_rq_regs`, `handle_det_buf_split`, `get_meta_and_pte_attr`, `get_surf_rq_param`, and `calculate_ttu_cursor`.

Important data structures are the display DML register and parameter structs named directly in the file: `display_rq_params_st`, `display_rq_regs_st`, `display_data_rq_regs_st`, `display_data_rq_sizing_params_st`, `display_data_rq_dlg_params_st`, `display_pipe_source_params_st`, `display_pipe_params_st`, `display_e2e_pipe_params_st`, `display_dlg_regs_st`, `display_ttu_regs_st`, `display_rq_dlg_params_st`, and `display_dlg_sys_params_st`.

## Control Flow

The RQ path begins in `dml20_rq_dlg_get_rq_reg()`. It zeroes the output register block, computes request parameters with `dml20_rq_dlg_get_rq_params()`, then converts those parameters to encoded register fields through `extract_rq_regs()`. The parameter builder determines whether the source is YUV420, computes luma request attributes through `get_surf_rq_param()`, optionally computes chroma attributes for dual-plane formats, then calls `handle_det_buf_split()` to decide luma/chroma swath height and DET allocation.

`get_surf_rq_param()` delegates the format/tiling/page-table details to `get_meta_and_pte_attr()`, using the viewport, pitch, meta pitch, source format, swizzle mode, macro tile size, scan direction, and luma/chroma selector. The resulting sizing parameters include chunk sizes, min chunk sizes, meta/DPTE group bytes, swath geometry, row byte counts, PTE group counts, and other fields later encoded into RQ registers.

The DLG path begins in `dml20_rq_dlg_get_dlg_reg()`. It first computes system-wide deadline inputs from all pipes using helper calls such as `get_wm_urgent`, `get_clk_dcf_deepsleep`, `get_urgent_extra_latency`, `get_wm_memory_trip`, `get_wm_dram_clock_change`, `get_wm_stutter_enter_exit`, `get_total_immediate_flip_bw`, and `get_total_immediate_flip_bytes`. It then computes the current pipe's RQ parameters and calls `dml20_rq_dlg_get_dlg_params()` to fill `dlg_regs` and `ttu_regs`.

`dml20_rq_dlg_get_dlg_params()` derives timing, scaling, vblank/vstartup, refclk-to-pixel clock ratios, swath widths, DPTE/meta groups, prefetch lines, VM/row request timing, delivery rates, cursor TTU delivery, QoS watermarks, and register-encoded fixed-point values. It includes many assertions that encoded register values fit expected bit widths.

`calculate_ttu_cursor()` handles cursor-specific request delivery timing for 2-bit and 32-bit cursors. It sizes cursor requests by cursor width and bpp, derives request counts, and computes prefetch/active refcycles per cursor request.

## Dependencies

The file includes `../display_mode_lib.h`, `../display_mode_vba.h`, `display_rq_dlg_calc_20.h`, and `../dml_inline_defs.h`. It depends on DML math, debug, assertion, and print helpers such as `dml_log2`, `dml_floor`, `dml_ceil`, `dml_round_to_multiple`, `dml_pow`, `dml_min`, `dml_max`, `ASSERT`, and `dml_print`.

The public DLG entry point depends on watermark and aggregate helper functions visible by name in the source: `get_wm_urgent`, `get_clk_dcf_deepsleep`, `get_urgent_extra_latency`, `get_wm_memory_trip`, `get_wm_dram_clock_change`, `get_wm_stutter_enter_exit`, `get_total_immediate_flip_bw`, and `get_total_immediate_flip_bytes`.

The code also depends on enums and fields for source format, macro tile size, swizzle mode, scan direction, cursor bpp, ODM/combine behavior, interlace, scaling taps/ratios, and clock configuration through the pipe parameter structs.

## Integration Points

`dml20_rq_dlg_get_rq_reg()` integrates with display pipe programming that needs request queue register values for luma and optional chroma planes. It fills chunk sizes, min chunk sizes, meta/DPTE group sizes, swath heights, PTE row heights, expansion modes, and plane base address split information.

`dml20_rq_dlg_get_dlg_reg()` integrates with per-pipe deadline and TTU programming. It consumes the whole pipe array for aggregate watermark and flip bandwidth context, then writes the selected pipe's DLG and TTU registers.

The file shares domain assumptions with the VBA calculator: source formats, 4:2:0 dual-plane handling, DCC metadata, GPUVM page-table rows, DET buffer sizing, prefetch timing, cstate/pstate watermarks, immediate flip bandwidth, and cursor delivery all need to line up with values produced by mode validation.

The debug print helpers (`print__rq_params_st`, `print__rq_regs_st`, `print__dlg_sys_params_st`, and lower-level `dml_print`) are integration points for DML diagnostic builds.

## Risks

- Register encoding uses logarithms, integer shifts, and fixed-point conversions. Off-by-one rounding changes can produce invalid or marginal hardware programming.
- The luma/chroma DET split logic depends on swath byte ratios and packed 10bpc adjustments. Incorrect source format classification can misplace chroma data or program an invalid `plane1_base_address`.
- `dml20_rq_dlg_get_dlg_reg()` accepts `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support`, but this implementation explicitly casts them to void. Callers may assume those flags affect this DCN20 path when they do not.
- Many output fields are constrained only by `ASSERT` range checks. If assertions are disabled or nonfatal, invalid calculations can flow into register programming.
- Timing math divides by pixel clock, refclk, DPPCLK, DISPCLK, scaling ratios, and request counts. Badly initialized pipe parameters can produce undefined or nonsensical register values.
- The file treats only 4:2:0 formats as dual-plane through `is_dual_plane()`. Any future format expansion must update both byte-per-element and dual-plane logic consistently.
- The implementation is sensitive to interlace and vblank/vstartup relationships; it prints warnings for questionable vblank ordering but still continues with calculations.

## Test and Build Signals

Build coverage should compile this file with the DML headers that define the display pipe, RQ, DLG, TTU, and watermark structs. The listed source shows no standalone unit tests.

Runtime/build-time diagnostics include `ASSERT` checks for refclk-to-pixel ratio, cursor width, and many encoded register field widths, plus `dml_print` traces for RQ sizing, DLG timing, delivery cycles, cursor timing, and warnings about vblank/vstartup inconsistencies.

Useful behavioral test signals are stable RQ register output for representative source formats and tiling modes, valid DLG/TTU fields for single and multi-pipe configurations, correct dual-plane chroma handling for `dm_420_8` and `dm_420_10`, register field values staying within asserted bit widths, and unchanged watermark/prefetch behavior across cstate and pstate enable combinations.
