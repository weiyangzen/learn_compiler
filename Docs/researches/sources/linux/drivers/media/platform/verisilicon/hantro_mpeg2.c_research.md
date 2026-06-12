# Research: sources/linux/drivers/media/platform/verisilicon/hantro_mpeg2.c

## Purpose
`hantro_mpeg2.c` provides common MPEG-2 decoder support: allocation/freeing of the quantization table buffer and copying V4L2 MPEG-2 quantisation matrices into the hardware's zigzag-indexed layout.

## Important APIs/Data Structures
- Static `zigzag[64]` maps scan order to matrix indices.
- `hantro_mpeg2_dec_copy_qtable(u8 *qtable, const struct v4l2_ctrl_mpeg2_quantisation *ctrl)` writes intra, non-intra, chroma intra, and chroma non-intra matrices into four 64-byte blocks.
- `hantro_mpeg2_dec_init(struct hantro_ctx *ctx)` allocates a coherent 256-byte qtable buffer.
- `hantro_mpeg2_dec_exit(struct hantro_ctx *ctx)` frees the qtable buffer.

## Control Flow
Codec initialization allocates the qtable DMA buffer and stores it in `ctx->mpeg2_dec.qtable`. For each MPEG-2 run, hardware-specific code calls `hantro_mpeg2_dec_copy_qtable()` with the current quantisation control, then writes the qtable DMA address to hardware. Exit frees the coherent buffer.

## Dependencies
It depends on `hantro.h` for context and DMA buffer fields plus V4L2 MPEG-2 quantisation control definitions visible through included headers.

## Integration Points
- `hantro_g1_mpeg2_dec.c` calls the copy helper and uses the allocated DMA address.
- Codec ops for MPEG-2 should wire these init/exit functions so the qtable exists before decode jobs run.

## Risks
- The copy helper silently returns if either pointer is NULL; decode may then use stale or zeroed qtable contents depending on prior state.
- The qtable buffer is fixed at four 64-entry tables; any future format extension would require resizing and hardware review.
- Exit assumes allocation happened; callers should keep init/exit pairing correct.

## Test/Build Signals
- Build validates the helper symbols against MPEG-2 run files.
- Runtime tests should decode streams with custom quantisation matrices and compare output against expected conformance behavior.
