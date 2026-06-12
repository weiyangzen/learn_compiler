# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_mpeg2.c

## Purpose
This file implements MPEG2 stateless decode setup for Cedrus, including quantization matrices, picture headers, reference buffers, source bitstream programming, interrupts, and trigger.

## Important APIs/Data Structures
The exported `cedrus_dec_ops_mpeg2` supplies `irq_clear`, `irq_disable`, `irq_status`, `setup`, and `trigger`. It consumes `struct v4l2_ctrl_mpeg2_sequence`, `struct v4l2_ctrl_mpeg2_picture`, and `struct v4l2_ctrl_mpeg2_quantisation` from `struct cedrus_run`.

## Control Flow
Setup enables MPEG mode, writes intra and non-intra quantization matrices, programs picture and dimension registers, resolves forward/backward reference buffers by timestamp, writes destination luma/chroma addresses, sets VLD source length/address/end, resets macroblock/error state, and enables interrupts plus motion-compensation cache bits. Trigger writes the MPEG2 hardware decode trigger. IRQ status checks status bits for success or error.

## Dependencies
It depends on V4L2 MPEG2 stateless controls, vb2 DMA-contig buffers, `cedrus_hw` helpers, and MPEG register definitions in `cedrus_regs.h`.

## Integration Points
`cedrus_video.c` selects `cedrus_dec_ops_mpeg2` for `V4L2_PIX_FMT_MPEG2_SLICE`; `cedrus_dec.c` fills the MPEG2 run controls before setup.

## Risks
Reference buffers are looked up by timestamp and missing references silently program zero addresses through helper behavior. Matrix/control payloads are assumed present. Width/height programming uses both sequence dimensions and `ctx->src_fmt` bounds.

## Test/Build Signals
Build requires MPEG2 stateless controls. Runtime validation includes correct MPEG2 request controls, successful interrupt completion, and no error bits in `VE_DEC_MPEG_STATUS`.
