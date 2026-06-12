# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g1_vp8_dec.c

## Purpose
`hantro_g1_vp8_dec.c` programs the G1 decoder for stateless VP8 frame decoding. It maps VP8 frame header controls, probability updates, segmentation, loop filter, quantization, partition layout, references, and prediction taps to G1 registers.

## Important APIs/Data Structures
- `hantro_g1_vp8_dec_run(struct hantro_ctx *ctx)` is the exported G1 VP8 run function.
- Static `struct hantro_reg` tables describe bitfields for DCT partition bases/start bits, loop-filter levels, macroblock/ref adjustments, quantizers, quantizer deltas, and prediction filter taps.
- `cfg_lf()`, `cfg_qp()`, `cfg_parts()`, `cfg_tap()`, `cfg_ref()`, and `cfg_buffers()` perform focused register setup.
- Uses `ctx->vp8_dec.segment_map` and `ctx->vp8_dec.prob_tbl` allocated by common VP8 init code outside this file.

## Control Flow
The run path applies V4L2 request controls, fetches the VP8 frame header, resets the segment map on keyframes, updates the probability table with `hantro_vp8_prob_update()`, writes global decoder config and VP8 mode fields, programs frame dimensions and boolean decoder state, then configures loop filter, quantization, partitions, taps, references, and output/probability/segment buffers. It completes request setup and starts decoding via `G1_REG_INTERRUPT_DEC_E`.

## Dependencies
It depends on `hantro_hw.h`, `hantro.h`, `hantro_g1_regs.h`, V4L2 VP8 stateless controls, and videobuf2 DMA-contig. It also depends on the global `hantro_vp8_dec_mc_filter` table and common VP8 buffer/probability helpers declared in `hantro_hw.h`.

## Integration Points
- `hantro_get_ref()` maps VP8 last/golden/alt timestamps to capture buffers, falling back to the current destination if missing.
- `hantro_get_dec_buf_addr()` routes output through postprocessor intermediate buffers when needed.
- The G1 IRQ handler completes the job; common driver request setup/completion wraps control lifetime.

## Risks
- VP8 partition address programming is alignment-sensitive: macroblock and DCT partitions are based on byte/bit offsets and 64-bit alignment masks.
- Missing references are tolerated with current-buffer fallback, which preserves hardware operation but can degrade output quality.
- Segment map ping/update behavior relies on keyframe reset and V4L2 segmentation flags matching hardware expectations.
- Prediction tap programming is skipped for nonzero VP8 versions; changing version handling could affect interpolation behavior.

## Test/Build Signals
- Build requires VP8 stateless control structures and common VP8 helper symbols.
- Runtime tests should include keyframes, interframes with all three refs, segmentation enabled/disabled, temporal map updates, multiple DCT partition counts, filter deltas, and malformed/missing references.
