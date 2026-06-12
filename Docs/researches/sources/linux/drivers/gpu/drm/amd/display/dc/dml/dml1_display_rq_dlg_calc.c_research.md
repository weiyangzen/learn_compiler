# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dml1_display_rq_dlg_calc.c

## Purpose
This file implements DCN1-era DML requestor (RQ), deadline generator (DLG), and TTU register calculations. It converts source surface geometry, tiling, VM/DCC metadata, clocks, scaler ratios, vblank timing, and watermark settings into RQ parameter structures and encoded DLG/TTU register fields.

Like the VBA file, it is hardware-derived spreadsheet-style code and intentionally preserves unusual coding patterns.

## Important APIs/Data Structures
- `dml1_rq_dlg_get_rq_params()` derives luma/chroma RQ sizing, DLG, and misc parameters from `_vcs_dpi_display_pipe_source_params_st`.
- `dml1_extract_rq_regs()` encodes `_vcs_dpi_display_rq_params_st` into `_vcs_dpi_display_rq_regs_st`, including chunk encodings, swath heights, expansion modes, and chroma plane base address.
- `dml1_rq_dlg_get_dlg_params()` calculates `_vcs_dpi_display_dlg_regs_st` and `_vcs_dpi_display_ttu_regs_st` from RQ/DLG parameters, DLG system parameters, full e2e pipe parameters, and C-state/P-state/VM/immediate-flip enables.
- Static helpers include `get_bytes_per_element()`, `is_dual_plane()`, `get_blk256_size()`, `get_refcyc_per_delivery()`, `get_vratio_pre()`, `get_swath_need()`, `get_blk_size_bytes()`, `extract_rq_sizing_regs()`, `handle_det_buf_split()`, `dml1_rq_dlg_get_row_heights()`, and `get_surf_rq_param()`.

## Control Flow
1. `dml1_rq_dlg_get_rq_params()` identifies YUV420/10bpc formats, calls `get_surf_rq_param()` for luma and optionally chroma, then calls `handle_det_buf_split()` to choose stored swath sizes and effective swath heights.
2. `get_surf_rq_param()` computes bytes per element, 256B block dimensions, swath width/request counts, metadata request geometry, meta chunking, meta PTE bytes per frame, VM page geometry, DPTE request shape, row heights, and DPTE group sizing.
3. `dml1_rq_dlg_get_row_heights()` repeats the row-height subset as a cross-check. `get_surf_rq_param()` asserts if the standalone function disagrees.
4. `dml1_extract_rq_regs()` turns sizes into log2 register encodings and chooses detile-buffer plane split for YUV420 based on luma/chroma stored swath ratio.
5. `dml1_rq_dlg_get_dlg_params()` zeroes output regs, computes reference-clock-to-pixel-clock ratios, vblank deadlines, prefetch budget, VM/meta/DPTE bytes, prefetch and flip bandwidth, destination lines for VM/row requests, prefetch vertical ratios, nominal/vblank PTE and meta timings, line delivery times, request delivery times, cursor delivery times, and QoS fields.
6. The function prints resulting TTU and DLG registers with the helper printers.

## Dependencies
- Includes `dml1_display_rq_dlg_calc.h`, `display_mode_lib.h`, and `dml_inline_defs.h`.
- Uses logger macros through `DTRACE()` and helper printers declared in `display_rq_dlg_helpers.h`.
- Relies on SOC/IP fields in `mode_lib->soc` and `mode_lib->ip`, including vmm page size, DET size, urgent latency, clock delays, and min vblank lines.
- Uses DML enums for source formats, swizzle modes, macro tile sizes, source scan direction, cursor bpp, and output format.

## Integration Points
- The output RQ/DLG/TTU register structures are intended for downstream hardware programming paths.
- Input e2e pipe structures are shared with the broader DML mode library and must carry clocks, viewport dimensions, scaler ratios, DCC/VM flags, tiling, cursor, and timing fields.
- The file integrates with `display_rq_dlg_helpers.c` for debug dumps and with `dml_inline_defs.h` for all rounding/log/pow behavior.

## Risks
- Several calculations divide by clocks, ratios, request counts, bandwidth totals, or row counts. Invalid zero values can fail late or produce undefined results.
- The code uses exact log2-style integer encoding, bit-width assertions, and power-of-two assumptions; non-power-of-two sizes can misencode registers.
- Dual-plane handling is limited to YUV420 paths, and comments note DCC for 4:2:0 and mode 4:2:2 limitations.
- `handle_det_buf_split()` contains a specific workaround for DEGVIDCN10-137 that forces luma/chroma request-size coupling.
- The row-height logic is duplicated between `get_surf_rq_param()` and `dml1_rq_dlg_get_row_heights()`; future fixes must update both or assertions trip.
- Cursor support only calculates cursor 0 in this path; cursor 1 fields remain defaulted.
- Many outputs are quantized by fixed-point scaling and asserted against hardware field widths. Boundary cases near limits need careful validation.

## Test/Build Signals
- Compilation covers type and field alignment with DML structures.
- Runtime `ASSERT()` checks cover key assumptions: prefill range, DPTE request shapes, prefetch budget, register field widths, cursor width, and row-height consistency.
- Useful focused tests should cover linear/tiled surfaces, vertical/horizontal scan, 4K/64K/256K macro tiles, 8/10/16/32/64 bpp formats, YUV420 dual-plane, DCC on/off, VM on/off, immediate flip, hsplit, interlace, small `htotal`, and cursor widths.
- Debug output from `print__rq_params_st()`, `print__ttu_regs_st()`, and `print__dlg_regs_st()` provides human-readable build/runtime signals.
