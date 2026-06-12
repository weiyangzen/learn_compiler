# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_rq_dlg_calc_20v2.c

## Purpose

This file implements the DCN 2.0v2 Display Mode Library calculations for request queue, display logic generator, and time-to-use register programming. It converts pipe source, timing, scaling, memory-page, and SoC/IP latency parameters into hardware register fields for RQ sizing, swath geometry, PTE/meta request grouping, prefetch deadlines, active delivery timing, cursor TTU, and QoS watermarks.

The file explicitly notes that it is hardware-provided, gcc-parseable calculation code and intentionally does not follow normal Linux style. That context matters: the calculations encode hardware contract behavior and should be changed conservatively.

## Important APIs/Data Structures

- Exported API:
  - `dml20v2_rq_dlg_get_rq_reg()` zeroes a `display_rq_regs_st`, computes internal RQ parameters from one pipe source, extracts register fields, and prints the result.
  - `dml20v2_rq_dlg_get_dlg_reg()` computes shared DLG system parameters, computes per-pipe RQ/DLG inputs, and fills `display_dlg_regs_st` plus `display_ttu_regs_st`.
- Internal RQ structures:
  - `display_rq_params_st` groups sizing, DLG-facing, and miscellaneous RQ data for luma and chroma planes.
  - `display_data_rq_sizing_params_st` carries chunk, meta chunk, dPTE group, and mPTE group byte sizes.
  - `display_data_rq_dlg_params_st` carries swath width, request counts, meta row sizes, dPTE row sizes, and per-row grouping bounds.
  - `display_data_rq_misc_params_st` carries full and stored swath byte counts plus 256-byte block dimensions.
- Internal DLG structures:
  - `display_dlg_sys_params_st` stores urgent, memory-trip, stutter, DRAM-clock-change, deepsleep DCFCLK, and immediate-flip aggregate timing values.
  - `display_dlg_regs_st` receives encoded DLG values such as `ref_freq_to_pix_freq`, `refcyc_per_htotal`, `dst_y_prefetch`, PTE/meta deadlines, line delivery timing, and cursor adjustments.
  - `display_ttu_regs_st` receives per-request delivery TTU values and QoS watermark/ramp settings.
- Key helpers:
  - `get_bytes_per_element()` maps source format and chroma selection to element byte size.
  - `is_dual_plane()` identifies YUV 4:2:0 formats that require chroma-plane processing.
  - `get_refcyc_per_delivery()` computes reference-clock cycles per line or per request based on vertical ratio, pixel clock, ODM combine, delivery width, and request count.
  - `get_meta_and_pte_attr()` derives swath, meta, and dPTE geometry from viewport, pitch, tiling, macro tile size, scan direction, page size, and buffer capacities.
  - `handle_det_buf_split()` chooses luma/chroma detile buffer partitioning and swath heights.
  - `calculate_ttu_cursor()` computes cursor request sizes and TTU delivery cycles.

## Control Flow

RQ calculation starts in `dml20v2_rq_dlg_get_rq_reg()`. It clears the output register structure, calls `dml20v2_rq_dlg_get_rq_params()`, and then calls `extract_rq_regs()` to encode internal values into register fields.

`dml20v2_rq_dlg_get_rq_params()` marks whether the source is YUV420 or YUV420 10 bpc, computes luma surface request parameters through `get_surf_rq_param()`, optionally computes chroma parameters for dual-plane formats, then calls `handle_det_buf_split()` to determine stored swath bytes and effective swath height.

`get_surf_rq_param()` selects viewport dimensions and pitches for luma or chroma, initializes fixed chunk sizes (`8192` data chunk bytes, `2048` meta chunk bytes, `2048` mPTE group bytes), and delegates geometric work to `get_meta_and_pte_attr()`.

`get_meta_and_pte_attr()` is the core RQ geometry routine. It computes 256-byte block dimensions, request-per-swath bounds, full swath bytes, meta request/row/chunk counts, meta PTE bytes per frame, virtual-memory page dimensions, dPTE request dimensions, dPTE row height/width bounds, dPTE bytes per row, and dPTE groups per row. Its branches distinguish linear versus tiled surfaces, horizontal versus vertical scan, 4 KB versus larger tile blocks, 4 KB versus 64 KB virtual pages, and luma/chroma buffer pressure.

DLG/TTU calculation starts in `dml20v2_rq_dlg_get_dlg_reg()`. It ignores the `vm_en`, `ignore_viewport_pos`, and `immediate_flip_support` parameters in this version, populates `display_dlg_sys_params_st` with helper-derived watermark and bandwidth values, computes RQ parameters for the target pipe, and calls `dml20v2_rq_dlg_get_dlg_params()`.

`dml20v2_rq_dlg_get_dlg_params()` first derives OTG-dependent timing values such as reference-clock to pixel-clock ratios, htotal-derived cycles, vblank end, min TTU vblank, and `min_dst_y_next_start`. It then calculates prefetch and active delivery quantities from source viewport, scaling ratios/taps, clocks, output timing, DPP/DISPCLK delays, DSC delay, cstate/pstate latency policy, and helper-provided prefetch rows. Finally it assigns encoded DLG and TTU register fields, clamps some nominal reference-cycle values to register width, asserts many field bounds, and prints both output structures.

Cursor TTU is handled late in the DLG path. For each present cursor, `calculate_ttu_cursor()` chooses a request size based on cursor bpp and width, computes request width/count, derives active cursor width after horizontal scaling, and fills prefetch/current cursor TTU delivery values.

## Dependencies

- Includes `../display_mode_lib.h` for the core `display_mode_lib` definition and SoC/IP parameter access.
- Includes `../display_mode_vba.h` for DML/VBA helper calculations such as watermarks, prefetch rows, scaler positioning, DSC delay, and bandwidth aggregates.
- Includes `display_rq_dlg_calc_20v2.h` for the exported function declarations.
- Includes `../dml_inline_defs.h` for math helpers and macros such as `dml_min`, `dml_max`, `dml_log2`, `dml_floor`, `dml_ceil`, `dml_round_to_multiple`, `dml_pow`, `dml_print`, and `ASSERT`.
- Relies on helper-defined structures and enums from the DML display stack: source format classes, swizzle modes, macro tile sizes, cursor bpp, pipe source/destination/output/clock/scaler structs, and RQ/DLG/TTU register structs.
- Calls `Calculate256BBlockSizes()` to obtain format- and tiling-specific block geometry.

## Integration Points

- The exported `dml20v2_*` functions are the versioned DCN 2.0v2 interface consumed by AMD display code that needs hardware register payloads after mode and pipe parameters are known.
- RQ output integrates with requestor programming: data/meta chunk sizing, PTE group sizing, swath height, expansion modes, and detile buffer plane offsets.
- DLG output integrates with timing/deadline programming: prefetch rows, PTE/meta delivery spacing, active line delivery, vblank behavior, scaler offsets, and reference-clock conversion factors.
- TTU output integrates with QoS programming: per-request delivery timing for luma, chroma, and cursors; low/high watermarks; fixed QoS levels; ramp disable flags; and minimum TTU in vblank.
- The multi-pipe inputs let helper functions compute shared clocks, watermarks, bandwidth, and timing pressure across all active routes while programming only `pipe_idx`.

## Risks

- The math is register-width sensitive. Numerous `ASSERT()` checks enforce 13-bit, 17-bit, 18-bit, 23-bit, and 24-bit style limits; overflow, truncation, or fixed-point scaling mistakes can produce invalid hardware programming.
- Several parameters are accepted but unused in `dml20v2_rq_dlg_get_dlg_reg()` (`vm_en`, `ignore_viewport_pos`, `immediate_flip_support`). Callers may assume these toggles alter behavior when this version does not.
- The code mixes double precision calculations with integer truncation, floor, ceiling, log2, and power-of-two rounding. Small changes can shift deadlines or request grouping by whole register units.
- Format and layout branches are subtle. Linear versus tiled, vertical versus horizontal scan, 4 KB versus 64 KB pages, 64 KB or larger tiles, YUV420 chroma, and YUV420 10 bpc packing all affect request geometry.
- `handle_det_buf_split()` assumes the passed configuration fits in the detile buffer and only adjusts request size/swath height within that assumption.
- Some comments flag unresolved hardware questions or version carryover, including DCC for 4:2:0, htotal handling for chroma meta chunks, and special handling for very small `htotal`.
- The file is hardware-derived "gospel"; style-only cleanup or refactoring could accidentally break the traceability and exactness expected by hardware validation.

## Test/Build Signals

- Build signal: successful compilation requires all DML helper structs, enums, math helpers, and VBA helper functions to be available and type-compatible.
- Link signal: the exported `dml20v2_rq_dlg_get_rq_reg()` and `dml20v2_rq_dlg_get_dlg_reg()` must satisfy consumers of `display_rq_dlg_calc_20v2.h`.
- Assertion signal: mode vectors should not trip field-size assertions for reference-cycle values, destination Y values, cursor width, dPTE row height, or prefetch-row constraints.
- Register-vector signal: known-good DCN 2.0v2 modes should produce stable `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st` encodings across source formats, tiling modes, scaling ratios, cursor configurations, ODM/MPC split modes, and cstate/pstate settings.
- Debug signal: `dml_print()` and `print__*_st()` calls expose intermediate and final values, which are useful for comparing against hardware spreadsheets or golden logs.
- Regression signal: changes to DML helpers such as watermark, prefetch, DSC delay, block-size, or clock calculations can alter this file's outputs even if this file itself is unchanged.
