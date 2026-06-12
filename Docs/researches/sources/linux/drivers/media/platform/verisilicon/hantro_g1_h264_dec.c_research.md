# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g1_h264_dec.c

## Purpose
`hantro_g1_h264_dec.c` programs the G1 decoder block for one stateless H.264 frame/field decode job. It translates prepared V4L2 H.264 controls and context state into G1 registers, reference lists, DPB addresses, and auxiliary table pointers.

## Important APIs/Data Structures
- `hantro_g1_h264_dec_run(struct hantro_ctx *ctx)` is the exported codec run function.
- `set_params()` writes H.264 SPS/PPS/decode-parameter state into decoder control registers, including profile features, MBAFF/field flags, QP offsets, CABAC, weighted prediction, ref counts, frame number, POC length, and stream payload length.
- `set_ref()` writes valid/long-term DPB bitmaps, reference picture numbers, P/B reference-list indices, and DPB buffer addresses.
- `set_buffers()` writes source stream, destination frame, optional DMV/motion-vector, and auxiliary table DMA addresses.
- Depends on prepared `ctx->h264_dec.ctrls`, `ctx->h264_dec.dpb`, `ctx->h264_dec.reflists`, and `ctx->h264_dec.priv`.

## Control Flow
The run function first calls `hantro_h264_dec_prepare_run()` to apply request controls, update DPB state, prepare CABAC/POC/scaling data, and build reference lists. It then fetches the source buffer, calls parameter/reference/buffer setup helpers, completes request setup through `hantro_end_prepare_run()`, writes the G1 configuration register with endian/swap/burst/timeout settings, and starts decoding by writing `G1_REG_INTERRUPT_DEC_E`.

## Dependencies
This file depends on V4L2 mem2mem and H.264 stateless controls through `hantro_hw.h`, `hantro_v4l2.h`, and `hantro_g1_regs.h`. It uses common H.264 helpers from `hantro_h264.c` for reference addresses, reference numbers, and prepare/init/exit state.

## Integration Points
- Called via a `struct hantro_codec_ops` run callback selected by format negotiation.
- Shares completion with `hantro_g1_irq()` and reset with `hantro_g1_reset()`.
- Uses `hantro_get_dec_buf_addr()` so decoded output may land in a postprocessor intermediate buffer.
- Consumes V4L2 request controls installed in `hantro_drv.c`.

## Risks
- DMV buffer offsets are hand-calculated from macroblock dimensions, profile, chroma format, and field parity; mistakes can corrupt appended reference metadata.
- Field decoding adjusts destination address by one aligned line for bottom fields; this assumes the capture buffer layout matches hardware expectations.
- Reference-list packing into G1 registers is dense and index-sensitive; changes in H.264 reflist preparation can break hardware interpretation.
- The stream length is limited by the target register field width from `G1_REG_DEC_CTRL3_STREAM_LEN`.

## Test/Build Signals
- Build coverage requires H.264 stateless control structures and G1 register macros.
- Runtime signals include successful H.264 frame-based/field-based request decode, correct DPB reuse, no watchdog timeout, and valid capture payloads. H.264 conformance streams stressing MBAFF, B frames, long-term refs, and scaling matrices are the most relevant tests.
