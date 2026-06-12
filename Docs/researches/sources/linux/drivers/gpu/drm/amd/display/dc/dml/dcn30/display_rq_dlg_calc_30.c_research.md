# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_rq_dlg_calc_30.c

## Purpose
This file implements the DCN 3.0 Display Mode Library request-queue, display-logic-generator, and TTU register calculations. It converts pipe geometry, tiling, scaling, virtual memory, watermark, and clock inputs into `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st` values used by AMD display hardware programming paths.

## Important APIs/Data Structures
- Public APIs: `dml30_rq_dlg_get_rq_reg()` and `dml30_rq_dlg_get_dlg_reg()`.
- Internal request helpers: `dml_rq_dlg_get_rq_params()`, `get_surf_rq_param()`, `get_meta_and_pte_attr()`, `handle_det_buf_split()`, `extract_rq_regs()`, and `extract_rq_sizing_regs()`.
- Internal DLG/TTU helpers: `dml_rq_dlg_get_dlg_params()`, `get_refcyc_per_delivery()`, and `calculate_ttu_cursor()`.
- Key data structures come from the DML helper headers: `display_mode_lib`, `display_pipe_params_st`, `display_e2e_pipe_params_st`, `display_rq_params_st`, `display_rq_dlg_params_st`, `display_dlg_sys_params_st`, and the register structs for RQ, DLG, and TTU programming.
- Source-format decisions are centralized through `is_dual_plane()`, treating YUV 4:2:0 formats and RGBE alpha as dual-plane cases.

## Control Flow
`dml30_rq_dlg_get_rq_reg()` zeroes the caller-provided register struct, derives `display_rq_params_st` for the pipe, then extracts hardware register encodings from the sizing and DLG request fields. The request path first calculates luma surface attributes, optionally calculates chroma/alpha attributes for dual-plane sources, and then splits DET buffer space between luma and chroma with 256B/128B request selection.

`get_meta_and_pte_attr()` is the core geometry routine. It derives bytes per element and 256B block dimensions, computes swath bounds, DCC metadata row/chunk properties, metadata PTE frame bytes, dPTE request shapes, row heights, request counts, and dPTE group sizes. It depends heavily on log2 arithmetic and DML rounding helpers to translate element-space geometry into register-ready powers of two.

`dml30_rq_dlg_get_dlg_reg()` derives system timing values such as urgent watermark, deepsleep DCFCLK, memory trip, stutter, DRAM clock-change, and immediate-flip totals. It then recalculates the pipe RQ parameters and feeds them into `dml_rq_dlg_get_dlg_params()`.

`dml_rq_dlg_get_dlg_params()` computes fixed-point DLG and TTU register values. It gathers OTG timing, pipe clocks, scaling ratios, tap counts, cursor settings, ODM split information, VM/prefetch row costs, line delivery cadence, and QoS levels. It writes register fields and uses `ASSERT()` to catch values outside expected hardware field widths.

## Dependencies
- Includes `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, `display_rq_dlg_calc_30.h`, and `display_mode_vba_30.h`.
- Calls DML math and debug helpers such as `dml_log2`, `dml_floor`, `dml_ceil`, `dml_round_to_multiple`, `dml_min`, `dml_max`, `dml_pow`, `dml_print`, and print helpers for DML structs.
- Calls DCN 3.0 VBA helpers such as `dml30_CalculateBytePerPixelAnd256BBlockSizes()`.
- Calls display RQ/DLG helper functions such as `get_wm_urgent()`, `get_clk_dcf_deepsleep()`, `get_tcalc()`, `get_min_ttu_vblank()`, `get_dst_y_prefetch()`, `get_dst_y_per_*()`, `get_vratio_prefetch_*()`, `get_dsc_delay()`, and VM/immediate-flip helpers.

## Integration Points
- The public functions are declared by `display_rq_dlg_calc_30.h` and are consumed by higher-level DC/DML bandwidth validation and hardware programming code.
- Inputs come from compacted DML pipe descriptions and SoC/IP limits stored in `display_mode_lib`.
- Outputs are register field structures rather than direct MMIO writes, so this file sits between mode validation math and the display resource/hardware programming layer.
- ODM combine and hsplit grouping logic is handled locally by inspecting `e2e_pipe_param[]`, making this file sensitive to how pipe arrays are compacted and grouped upstream.

## Risks
- Many calculations assume power-of-two sizes and use unsigned shifts/log2 values; invalid pitches, page sizes, swath dimensions, or zero request counts can underflow or divide by zero.
- Several comments mark known uncertainty: luma/chroma chunk-size selection, cursor handling, DCC chroma register assumptions, magic small-`htotal` behavior, and TODOs around ODM/full recout width.
- `ASSERT()` checks guard many register field limits, but production behavior depends on build-time assertion handling.
- The DET buffer split policy changes luma/chroma stored swath sizes and swath heights; regressions here can cause bandwidth underestimation or incorrect request expansion mode.
- Dynamic metadata with GPUVM uses an explicitly marked interim calculation, which may be less robust than the rest of the DML-derived path.

## Test/Build Signals
- A successful build must resolve all DML helper declarations and DCN 3.0 VBA symbols included through the listed headers.
- Runtime validation signals include DML debug prints for RQ parameters, system DLG parameters, DLG register fields, and TTU register fields.
- Assertion coverage is extensive for fixed-point ranges such as `refcyc_per_*`, `dst_y_*`, QoS watermarks, and VM group fields.
- Useful test cases should cover linear and tiled surfaces, horizontal and vertical source scans, single-plane and dual-plane formats, hostvm/gpuvm enablement, cursor widths, ODM combine, hsplit, DSC, immediate flip, and low-`htotal` timings.
