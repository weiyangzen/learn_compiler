# Research: sources/linux/drivers/media/platform/verisilicon/hantro_vp8.c

## Purpose
This file provides VP8-specific support shared by the Hantro decoder path: hardware probability-table packing, motion-compensation filter coefficients, and allocation/free of VP8 auxiliary decode buffers. It translates V4L2 VP8 frame entropy controls into the byte layout expected by the hardware.

## Important APIs/Data Structures
- `struct vp8_prob_tbl_packed`: packed hardware probability table containing skip/intra/reference probabilities, segmentation probabilities, luma/chroma prediction probabilities, motion-vector probabilities, coefficient probabilities, and padding.
- `hantro_vp8_dec_mc_filter[8][6]`: exported interpolation filter taps at 7-bit precision.
- `hantro_vp8_prob_update()`: writes VP8 entropy probabilities from `struct v4l2_ctrl_vp8_frame` into `ctx->vp8_dec.prob_tbl.cpu`.
- `hantro_vp8_dec_init()`: allocates coherent DMA buffers for the segment map and probability table.
- `hantro_vp8_dec_exit()`: frees VP8 auxiliary DMA buffers.
- `ctx->vp8_dec.segment_map` and `ctx->vp8_dec.prob_tbl`: hardware-facing coherent buffers represented as `struct hantro_aux_buf`.

## Control Flow
`hantro_vp8_dec_init()` computes the segment-map size from macroblock width and height, rounds it for hardware alignment, allocates a coherent segment map, then allocates the packed probability table. On probability-table allocation failure it frees the segment map before returning `-ENOMEM`.

`hantro_vp8_prob_update()` starts at the probability table CPU pointer, writes first-level frame and segmentation probabilities, advances to luma/chroma mode probabilities, then packs motion-vector probability groups in hardware order. It later jumps to fixed offsets for coefficient header and footer sections and copies the V4L2 coefficient probability tensor into the packed layout with explicit zero padding in unused bytes.

`hantro_vp8_dec_exit()` is the symmetric teardown path and releases both coherent buffers through the device from `ctx->dev`.

## Dependencies
- Includes `hantro.h` for context, device, auxiliary-buffer, and VP8 hardware context definitions.
- Consumes V4L2 VP8 controls such as `struct v4l2_ctrl_vp8_frame`, `struct v4l2_vp8_entropy`, and VP8 probability-count constants.
- Uses kernel helpers `DIV_ROUND_UP`, `round_up`, and DMA coherent allocation/free APIs.

## Integration Points
- The IMX8M variant file maps `HANTRO_MODE_VP8_DEC` to `hantro_vp8_dec_init()` and `hantro_vp8_dec_exit()` for VP8 decoder streaming lifecycle.
- The VP8 hardware run path can consume `ctx->vp8_dec.prob_tbl.dma` and `ctx->vp8_dec.segment_map.dma`.
- V4L2 request controls provide per-frame entropy state passed to `hantro_vp8_prob_update()`.

## Risks
- The packed probability layout relies on fixed offsets and manual pointer increments; off-by-one errors would silently corrupt hardware probability state.
- The coefficient table is split into header and footer sections with different grouping widths, so the V4L2 tensor order must remain aligned with hardware expectations.
- Segment-map sizing is tied to 16x16 macroblock geometry and 64-byte rounding; resolution or alignment changes can affect DMA size.
- `hantro_vp8_dec_exit()` assumes both buffers were allocated successfully before teardown is called by the codec lifecycle.

## Test/Build Signals
- Build catches struct and constant mismatches against V4L2 VP8 control definitions.
- VP8 decode tests should exercise streams with segmentation, non-default entropy updates, and varied resolutions.
- DMA allocation failure injection should verify the init unwind path frees the segment map.
- Runtime decode corruption, hardware timeouts, or bad reference segmentation behavior are strong signals of probability-table packing issues.
