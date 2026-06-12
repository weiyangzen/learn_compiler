# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.c

## Purpose

This file contains HEVC helper logic shared by Rockchip decoder backends. It computes tile dimensions, translates HEVC scaling matrices into hardware layout, expands SPS short- and long-term reference-picture sets, resolves DPB buffers, negotiates decoded formats, and gathers per-run V4L2 control state.

## Important APIs/Data Structures

- `struct calculated_rps_st_set` is an internal expanded representation of an HEVC short-term reference picture set.
- `compute_tiles_uniform()` and `compute_tiles_non_uniform()` derive tile column widths and row heights from PPS state and CTB dimensions.
- `rkvdec_hevc_assemble_hw_scaling_list()` translates and caches scaling matrices in `struct scaling_factor`.
- `rkvdec_hevc_assemble_hw_rps()` fills the hardware RPS structure using SPS short-term and long-term RPS controls.
- `get_ref_buf()` maps active HEVC DPB entries by timestamp to capture buffers and falls back to the current destination buffer.
- `rkvdec_hevc_adjust_fmt()` and `rkvdec_hevc_get_image_fmt()` provide format negotiation helpers.
- `rkvdec_hevc_run_preamble()` collects decode params, slice params, SPS, PPS, scaling matrix, optional extended SPS ST/LT RPS controls, and common buffers.

## Control Flow

Tile helpers are direct loops over PPS tile counts. Scaling-list assembly first compares the current matrix with a cache; if unchanged, it returns early. Otherwise it flattens matrix groups through `variant->ops->flatten_matrices()`, inserts required 32x32 padding and DC coefficients, then updates the cache.

RPS flow begins in `rkvdec_hevc_assemble_hw_rps()`. Short-term preparation skips when no extended ST RPS exists or the cache matches, otherwise it allocates calculated ST sets, expands each set either by prediction from a previous set or by direct delta calculation, writes the packed hardware short-term sets, frees temporary memory, and updates the cache. Long-term RPS assembly separately copies SPS long-term POC LSBs and used flags when present.

Run preamble is control lookup only: it populates pointers from the V4L2 control handler, records slice count from the slice-params control's element count, and conditionally looks up extended RPS controls based on context capability flags.

## Dependencies

- Uses V4L2 HEVC stateless control types through included kernel media headers.
- Uses videobuf2/mem2mem buffer lookup and capture queue access.
- Depends on `rkvdec.h` for context, variant operations, and image formats.
- Depends on `rkvdec-hevc-common.h` for hardware RPS/scaling structs and exported helper declarations.

## Integration Points

- `rkvdec-hevc.c` uses scaling-list assembly, buffer lookup, format helpers, and run preamble directly.
- Variant-specific `flatten_matrices()` is an important hook; the common helper delegates matrix ordering to the selected hardware variant.
- Extended SPS RPS controls are optional and gated by `ctx->has_sps_st_rps` and `ctx->has_sps_lt_rps`.
- DPB timestamps from userspace controls integrate with capture buffers through `vb2_find_buffer()`.

## Risks

- `rkvdec_hevc_prepare_hw_st_rps()` allocates temporary storage but does not check for allocation failure before use in the shown code path.
- Cache comparison for short-term RPS uses `sizeof(struct v4l2_ctrl_hevc_ext_sps_st_rps)` rather than multiplying by the number of SPS RPS entries, so cache semantics depend on how the control data is represented.
- `set_ref_poc()` handles POC slots 0 through 14; callers must ensure expanded sets do not exceed the hardware layout.
- Scaling-list layout includes hardware-specific padding and reordered 32x32 matrices, so changes must be validated on the target variant.
- `get_ref_buf()` falls back to the destination buffer for missing references, avoiding invalid DMA but potentially concealing DPB timestamp errors.

## Test/Build Signals

- Build signal: compilation verifies access to current V4L2 HEVC extended RPS controls and variant matrix-flattening hooks.
- Format signal: SPS controls should map 8-bit and 10-bit 4:2:0 streams to the expected image formats.
- Runtime signal: HEVC streams with tiles, scaling lists, B slices, long-term references, and predicted short-term RPS should decode correctly.
- Debug signal: missing DPB buffers manifest as fallback reference addresses rather than immediate errors, so visual/reference corruption is a key validation signal.
