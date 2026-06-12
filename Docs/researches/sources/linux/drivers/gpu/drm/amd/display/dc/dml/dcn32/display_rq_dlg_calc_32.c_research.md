# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_rq_dlg_calc_32.c

## Purpose
This file converts DCN32 DML/VBA timing and request calculations into hardware-facing request queue, display logic generator, and TTU register structures. It is the DCN32 implementation behind the DML function table's v2 request/DLG callbacks.

## Important APIs/data structures
The public entry points are `dml32_rq_dlg_get_rq_reg` and `dml32_rq_dlg_get_dlg_reg`. They fill `display_rq_regs_st`, `display_dlg_regs_st`, and `display_ttu_regs_st` from `display_e2e_pipe_params_st` plus `display_mode_lib` state. The local `is_dual_plane` helper treats 420 and RGBE-alpha formats as having luma/chroma or plane0/plane1 register paths.

`dml32_rq_dlg_get_rq_reg` encodes chunk sizes, minimum chunk sizes, meta chunk sizes, PTE/MPTE group sizes, swath heights, PTE row heights, expansion modes, and the detile buffer plane1 base address. `dml32_rq_dlg_get_dlg_reg` encodes refclk-to-pixel ratios, vblank timing, prefetch/VM/row line counts, ODM-combine hblank offsets, line/request delivery rates, cursor TTU values, QoS watermarks, and fixed-point register fields.

## Control flow
`dml32_rq_dlg_get_rq_reg` zeroes the output, pulls sizing values through `get_*` VBA helper accessors, normalizes 64 KiB chunks by clearing minimum chunk size, mirrors luma sizing into chroma unless RGBE-alpha has a separate alpha chunk size, and encodes powers-of-two with `dml_log2`. It then derives detile buffer placement: non-dual-plane gets base 0, phantom dual-plane assigns half of a 1 MiB buffer to plane1, and normal dual-plane chooses either half-buffer or a 2/3 luma split based on stored luma/chroma swath byte ratio.

`dml32_rq_dlg_get_dlg_reg` zeroes DLG/TTU outputs, computes refclk-to-pixel fixed-point values, fetches minimum vblank TTU and prefetch quantities, adjusts hblank end for 2-to-1 or 4-to-1 ODM combine by discovering split-pipe group indices, converts many VBA values from microseconds to refclk cycles, and writes fixed-point register encodings. It clamps several VM/PTE nominal fields to 23-bit maxima, asserts register range assumptions, prints debug/register dumps, and returns through the output structs.

## Dependencies
The file includes `display_mode_lib.h`, `display_mode_vba.h`, `dml_inline_defs.h`, and its own header. It depends heavily on helper accessors such as `get_pixel_chunk_size_in_kbyte`, `get_dst_y_prefetch`, `get_refcyc_per_*`, `get_swath_height_*`, and register print helpers supplied outside this file by the DML helper layer.

## Integration points
`display_mode_lib.c` installs these functions in `dml32_funcs` as `rq_dlg_get_dlg_reg_v2` and `rq_dlg_get_rq_reg_v2` for `DML_PROJECT_DCN32`. Resource and validation code that asks DML for RQ/DLG/TTU register programming reaches this file through that function table.

## Risks
The register encodings are sensitive to fixed-point scaling and integer truncation. Several assumptions are enforced with `ASSERT`, including `ref_freq_to_pix_freq < 4`, cursor count no greater than one, bounded prefetch line counts, and many 13/14/17/23/24-bit register limits. The code has explicit FIXME/TODO comments around chunk-size expansion and ODM support checks, and the dual-plane detile split can divide by `stored_swath_c_bytes`, so upstream DML values must be valid.

## Test/build signals
Compilation validates the callback signatures and struct fields. Runtime signals include DML debug prints, `print__rq_regs_st`, `print__dlg_regs_st`, `print__ttu_regs_st`, assertion failures, underflow behavior, and mode-set validation for dual-plane, RGBE-alpha, cursor, VM, dynamic metadata, and ODM-combine cases.
