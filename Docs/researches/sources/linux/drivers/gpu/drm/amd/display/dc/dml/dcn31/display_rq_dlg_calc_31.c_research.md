# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_rq_dlg_calc_31.c

## Purpose

This file implements the DCN31 RQ/DLG/TTU calculation path. It translates display pipe parameters and VBA outputs into request queue sizing fields, detile buffer split decisions, metadata/PTE request geometry, DLG timing registers, and TTU delivery timing registers.

## Important APIs/data structures

- Public APIs:
  - `dml31_rq_dlg_get_rq_reg(...)` computes and extracts `display_rq_regs_st` for one pipe.
  - `dml31_rq_dlg_get_dlg_reg(...)` computes `display_dlg_regs_st` and `display_ttu_regs_st` for a selected pipe in an end-to-end pipe array.
- Core internal structures:
  - `display_rq_params_st` carries sizing, DLG, and misc RQ parameters before register extraction.
  - `display_data_rq_sizing_params_st`, `display_data_rq_dlg_params_st`, and `display_data_rq_misc_params_st` hold per-plane request sizing, metadata/PTE geometry, and swath information.
  - `display_dlg_sys_params_st` stores watermark and flip bandwidth data read from VBA helper accessors before DLG calculation.
- Important helpers include `is_dual_plane`, `get_refcyc_per_delivery`, `get_blk_size_bytes`, `extract_rq_sizing_regs`, `extract_rq_regs`, `handle_det_buf_split`, `get_meta_and_pte_attr`, `get_surf_rq_param`, `dml_rq_dlg_get_rq_params`, `calculate_ttu_cursor`, and `dml_rq_dlg_get_dlg_params`.

## Control flow

`dml31_rq_dlg_get_rq_reg` zeroes the output register struct, calls `dml_rq_dlg_get_rq_params`, and then converts the derived request parameters into encoded register fields with `extract_rq_regs`. The RQ parameter path identifies dual-plane formats, computes luma and optional chroma/alpha surface parameters, calculates metadata and PTE geometry, and then chooses detile buffer swath storage and swath heights.

`dml31_rq_dlg_get_dlg_reg` first populates system timing and watermark fields through VBA accessor calls such as urgent watermark, deepsleep clock, memory trip, stutter, and immediate flip totals. It then recalculates RQ parameters for the target pipe and calls `dml_rq_dlg_get_dlg_params`.

`dml_rq_dlg_get_dlg_params` performs the main DLG/TTU flow: it reads OTG timing, clock ratios, interlace state, scaler ratios, taps, viewport sizes, swath/PTE/meta counts, and VBA prefetch values; determines vblank and vready fields; handles ODM combine pipe offsets; calculates line and request delivery times; calculates cursor TTU when present; and finally packs fixed-point register values with assertions and saturation for register-width limits.

## Dependencies

The file includes `../display_mode_lib.h`, `../display_mode_vba.h`, `../dml_inline_defs.h`, its own header, and `../dcn30/display_mode_vba_30.h`. It relies heavily on DML math helpers (`dml_log2`, `dml_floor`, `dml_ceil`, `dml_round_to_multiple`, `dml_min`, `dml_pow`), debug/validation macros (`dml_print`, `ASSERT`), DCN30 byte/block sizing (`dml30_CalculateBytePerPixelAnd256BBlockSizes`), and many VBA result accessors (`get_dst_y_prefetch`, `get_vratio_prefetch_l`, `get_refcyc_per_vm_group_vblank_in_us`, and related functions).

## Integration points

The implementation sits between high-level DML/VBA validation and low-level hardware register programming. It consumes pipe source/destination/scaler parameters from `display_pipe_params_st` and `display_e2e_pipe_params_st`, plus SoC/IP limits from `display_mode_lib`, and produces register structs that downstream display code can program or compare in tests. It integrates with DCN31 dual-plane handling for 4:2:0 and RGBE alpha, with VM/HostVM page table geometry, cursor delivery timing, ODM combine, and DCC metadata request sizing.

## Risks

- Register encodings depend on powers of two and fixed-point scaling; invalid inputs can trip assertions or silently clamp values to register maxima.
- Several calculations divide by values derived from pipe state, such as pixel clock, request counts, PTE group counts, metadata chunks, scaler ratios, and vratio. Bad or incomplete pipe parameters can cause invalid arithmetic.
- The DLG path contains policy parameters that are explicitly cast to unused in `dml_rq_dlg_get_dlg_params`, so callers may expect cstate, pstate, VM, viewport, or immediate flip flags to alter behavior when this implementation is mostly driven by VBA accessors instead.
- Detile buffer split and swath sizing are sensitive to surface format, tiling, rotation/access direction, pitch, and 10bpc packing. Small changes can affect underflow risk or register compatibility.
- ODM combine handling reconstructs pipe grouping locally and assumes combine factors from `odm_combine`; incorrect compacted pipe ordering or group metadata can shift `refcyc_h_blank_end`.

## Test/build signals

Build coverage should catch signature, include, enum, and struct-field drift against the DML helper types. Functional tests should compare generated RQ, DLG, and TTU registers against known-good vectors for linear and tiled surfaces, 4KB/64KB/256KB macro tiles, single-plane and dual-plane formats, 4:2:0 10bpc packing, HostVM and GPUVM, vertical source scan, cursor widths and bpp modes, interlaced timings, split/ODM combine modes, and boundary cases near register-width assertions or clamps.
