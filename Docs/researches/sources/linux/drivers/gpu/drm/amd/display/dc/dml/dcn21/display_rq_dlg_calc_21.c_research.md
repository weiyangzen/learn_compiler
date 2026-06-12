# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_rq_dlg_calc_21.c

## Purpose
This file implements the DCN 2.1 Display Mode Library calculations that turn pipe source, timing, scaling, tiling, VM, DCC, cursor, and watermark inputs into request queue (RQ), display logic generator (DLG), and time-to-use (TTU) register payloads. It is explicitly treated as hardware-derived calculation code, so its unusual style and hard-coded register formulas are part of the contract.

## Important APIs/Data Structures
- Public entry points are `dml21_rq_dlg_get_rq_reg()` and `dml21_rq_dlg_get_dlg_reg()`.
- Main inputs are `struct display_mode_lib`, `display_pipe_params_st`, and compacted `display_e2e_pipe_params_st` arrays.
- Main outputs are `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st`.
- Intermediate state is carried through `display_rq_params_st`, `display_data_rq_sizing_params_st`, `display_data_rq_dlg_params_st`, `display_data_rq_misc_params_st`, and `display_dlg_sys_params_st`.
- Format and tiling decisions depend on enums such as `source_format_class`, `source_macro_tile_size`, cursor bpp, scan direction, swizzle mode, ODM combine, host VM, and DCC enablement.

## Control Flow
- `dml21_rq_dlg_get_rq_reg()` zeroes the output register struct, calls `dml_rq_dlg_get_rq_params()`, then converts sizing fields into hardware register encodings with `extract_rq_regs()`.
- `dml_rq_dlg_get_rq_params()` computes luma parameters, optionally computes chroma parameters for 4:2:0 formats, then calls `handle_det_buf_split()` to choose stored swath bytes and swath heights based on detile buffer capacity.
- `get_surf_rq_param()` sets standard chunk sizes, mpte group size, ODM-adjusted viewport extents, and delegates to `get_meta_and_pte_attr()`.
- `get_meta_and_pte_attr()` is the dense surface model: it derives 256-byte block dimensions, swath width, full swath bytes, meta request/row/chunk counts, VM page dimensions, dPTE request shapes, dPTE row height, bytes per row, and dPTE group sizing.
- `dml21_rq_dlg_get_dlg_reg()` builds system timing parameters from watermark helper APIs, recomputes RQ data for the selected pipe, then calls `dml_rq_dlg_get_dlg_params()`.
- `dml_rq_dlg_get_dlg_params()` computes timing registers, prefetch windows, line wait, VM/row timing, active delivery rates, PTE/meta rates, cursor TTU, QoS fields, and fixed-point register encodings.
- `calculate_ttu_cursor()` handles cursor request size selection and cursor delivery timing for prefetch and active periods.

## Dependencies
- Includes `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, and its local header.
- Uses shared DML helper APIs such as `dml_min`, `dml_max`, `dml_log2`, `dml_floor`, `dml_ceil`, `dml_pow`, `dml_round_to_multiple`, `Calculate256BBlockSizes`, and diagnostic print helpers.
- Uses DLG helper APIs for watermarks, deepsleep clock, DSC delay, scaler position, prefetch ratios, VM group timing, immediate flip bandwidth, and calculated row timings.
- Reads SoC/IP limits from `mode_lib->soc` and `mode_lib->ip`, including detile buffer size, VM page size, PTE buffers, delays, min vblank, DCC/VM latency, and clock-related values.

## Integration Points
- Called by the DCN 2.1 bandwidth and programming path when DML has validated a pipe configuration and needs concrete RQ/DLG/TTU register values.
- The RQ outputs feed hardware request queue programming for luma/chroma chunks, PTE/meta group sizes, swath heights, expansion modes, and detile-buffer plane split.
- The DLG/TTU outputs feed timing and QoS programming for prefetch, active delivery, VM/PTE/meta service, cursor request delivery, and vblank timing.
- The file depends on upstream DML validation to provide legal timing, viewport, tiling, and clock inputs; it asserts or clamps where register field ranges would otherwise be exceeded.

## Risks
- Many calculations assume powers of two, nonzero pitches, valid viewport dimensions, and hardware-supported tiling/format combinations. Bad inputs can cause invalid log/shift/division behavior.
- Register fixed-point fields have tight bit limits; several paths use `ASSERT()` or max clamps, so a configuration can fail late if validation and register calculation disagree.
- Dual-plane 4:2:0, vertical scan, linear surfaces, host VM, 4 KB versus 64 KB page/tile shapes, ODM combine, and cursor widths all alter formulas and are easy regression points.
- Comments note known limitations or assumptions, including hardware gospel style, DCC for 4:2:0 handling, min-vblank adjustment, and TODO/FIXME areas around repeated logic and some chroma/meta calculations.
- Detile buffer split and 128-byte request fallback directly affect swath height and memory fetch behavior; small changes can create underflow-sensitive timing differences.

## Test/Build Signals
- Build signal: successful compilation of the AMD DC DML DCN 2.1 objects that include this source and its header.
- Runtime validation signal: DML debug prints from `DML_DLG` and register dump helpers should show nonzero, range-valid RQ/DLG/TTU outputs for representative pipe modes.
- Assertion signal: `ASSERT()` failures around ref cycles, row timing, cursor width, prefetch budget, or register field widths indicate invalid inputs or formula regressions.
- Scenario coverage should include single-plane RGB, 4:2:0 8/10 bpc, linear and tiled surfaces, horizontal and vertical scan, host VM, DCC, ODM combine, interlaced timing, immediate flip, and cursor-enabled pipes.
