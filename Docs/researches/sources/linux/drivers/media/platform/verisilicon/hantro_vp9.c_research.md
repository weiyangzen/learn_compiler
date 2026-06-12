# Research: sources/linux/drivers/media/platform/verisilicon/hantro_vp9.c

## Purpose
This file initializes and tears down Hantro G2 VP9 decoder auxiliary memory. It sizes tile-edge, bitstream-control, segment-map, probability, counter, and tile-info buffers, and maps the hardware count table into the V4L2 VP9 count structures used after decoding.

## Important APIs/Data Structures
- `hantro_vp9_dec_init()`: validates VP9 support in the active variant, allocates all VP9 coherent buffers, zeros them, and initializes count-table pointer mappings.
- `hantro_vp9_dec_exit()`: frees the VP9 `misc`, `segment_map`, and `tile_edge` coherent buffers.
- `hantro_vp9_tile_filter_size()`, `hantro_vp9_bsd_control_size()`, `hantro_vp9_segment_map_size()`, `hantro_vp9_prob_tab_size()`, `hantro_vp9_count_tab_size()`, and `hantro_vp9_tile_info_size()`: sizing helpers for hardware memory regions.
- `init_v4l2_vp9_count_tbl()`: maps fields inside `struct symbol_counts` to `ctx->vp9_dec.cnts` pointers.
- `get_coeffs_arr()` and `get_eobs1()`: select transform-size-specific coefficient and EOB count arrays inside `struct symbol_counts`.
- `ctx->vp9_dec`: owns offsets such as `bsd_ctrl_offset`, `ctx_counters_offset`, `tile_info_offset`, and `segment_map_size`.

## Control Flow
Initialization first searches the variant decode format table for `V4L2_PIX_FMT_VP9_FRAME` and uses that format's maximum dimensions as the allocation basis. It allocates one `tile_edge` buffer containing tile-filter data followed by BSD control data, then allocates a double-sized segment map so the hardware can alternate between two areas.

The `misc` buffer is laid out as probability table, counter table, and tile-info table. Offsets are stored in `ctx->vp9_dec` before allocation size is finalized. After successful allocation and zeroing, `init_v4l2_vp9_count_tbl()` builds the pointer graph from the hardware counter memory to the V4L2 VP9 count view, including special handling for transform-size coefficient and EOB count arrays.

Failure paths unwind in reverse allocation order: a failed segment-map allocation frees tile-edge memory, while failed misc allocation frees segment-map and tile-edge memory.

## Dependencies
- Includes Linux types and V4L2 mem2mem headers plus local `hantro.h`, `hantro_hw.h`, and `hantro_vp9.h`.
- Depends on `struct hantro_g2_all_probs` and `struct symbol_counts` from `hantro_vp9.h`.
- Uses DMA coherent allocation/free and kernel rounding helpers.
- Relies on the active `struct hantro_variant` decode format table to discover VP9 maximum dimensions.

## Integration Points
- IMX8M G2 codec ops map VP9 streaming lifecycle to `hantro_vp9_dec_init()`, `hantro_g2_vp9_dec_run()`, `hantro_g2_vp9_dec_done()`, and `hantro_vp9_dec_exit()`.
- The hardware run path uses the DMA addresses and offsets prepared here.
- The VP9 done path can use the initialized V4L2 count-table pointers to update probabilities after hardware decode.
- Format negotiation in `hantro_v4l2.c` adds VP9 motion-vector side data sizing for decoded capture buffers.

## Risks
- Allocation sizes are based on maximum variant dimensions; wrong format-table limits would under-allocate hardware scratch buffers.
- The `misc` buffer is manually partitioned by offset; any struct-layout change in `hantro_vp9.h` must preserve the rounded sizes and offsets.
- `init_v4l2_vp9_count_tbl()` maps many nested arrays by pointer; mismatched dimensions would corrupt probability update accounting.
- `MAX_TILE_COLS`, `MAX_TILE_ROWS`, and `MAX_NUM_TILE_COLS` are hardware assumptions and must align with register programming elsewhere.

## Test/Build Signals
- Build should catch missing VP9 struct fields or incompatible V4L2 VP9 counter definitions.
- VP9 decode tests with multiple tile columns/rows, segmentation, and probability updates should exercise every allocated region.
- Fault-injection around DMA allocation should verify all init failure labels release prior buffers.
- Runtime signals include correct post-frame probability/count updates, no DMA overrun warnings, and stable decode across maximum supported resolutions.
