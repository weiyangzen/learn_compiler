# Research: sources/linux/drivers/media/platform/verisilicon/hantro_g1_mpeg2_dec.c

## Purpose
`hantro_g1_mpeg2_dec.c` programs the G1 decoder block for stateless MPEG-2 picture decoding. It converts MPEG-2 sequence, picture, and quantisation controls into G1 decoder registers and reference-buffer addresses.

## Important APIs/Data Structures
- `hantro_g1_mpeg2_dec_run(struct hantro_ctx *ctx)` is the exported G1 MPEG-2 run function.
- Local register macros define legacy G1 MPEG-2 bitfields for stream/output/reference/qtable addresses and decoder control registers.
- `hantro_g1_mpeg2_dec_set_quantisation()` copies V4L2 quantisation matrices into the coherent qtable buffer using `hantro_mpeg2_dec_copy_qtable()` and writes the qtable DMA address.
- `hantro_g1_mpeg2_dec_set_buffers()` resolves forward/backward references by timestamp, writes stream/output/reference addresses, and handles field-specific output/reference placement.

## Control Flow
The run path fetches current source/destination buffers, applies request controls with `hantro_start_prepare_run()`, reads MPEG-2 sequence and picture controls, programs global decoder config, MPEG-2 mode, picture dimensions, scan/field/motion-vector flags, stream length, motion f-codes, start macroblock, and APF threshold. It then writes quantisation and buffer addresses, completes request setup with `hantro_end_prepare_run()`, and starts hardware through `G1_REG_INTERRUPT_DEC_E`.

## Dependencies
This file depends on V4L2 stateless MPEG-2 controls, videobuf2 DMA-contig, `hantro.h`, `hantro_hw.h`, and `hantro_g1_regs.h`. Quantisation table allocation and zigzag copying are provided by `hantro_mpeg2.c`.

## Integration Points
- Uses `hantro_get_ref()` to map MPEG-2 reference timestamps to capture buffers.
- Uses `hantro_get_dec_buf_addr()` for postprocessor-aware destination addresses.
- Completion is handled by the common G1 IRQ and driver job-finish path.

## Risks
- Reference fallback to the current frame is necessary for missing references but can hide upstream reference-management errors.
- Field-picture address adjustment assumes an interleaved field layout with an aligned width offset.
- The file duplicates some G1 macros instead of using only `hantro_g1_regs.h`; macro divergence is possible if register definitions change.
- Quantisation control absence would leave `hantro_mpeg2_dec_copy_qtable()` as a no-op, but hardware still receives the qtable DMA address.

## Test/Build Signals
- Build should validate MPEG-2 stateless control availability and the qtable helper symbol.
- Runtime tests should cover I/P/B pictures, progressive and interlaced sequences, top/bottom field pictures, alternate scan, custom quantisation matrices, and missing/invalid reference timestamps.
