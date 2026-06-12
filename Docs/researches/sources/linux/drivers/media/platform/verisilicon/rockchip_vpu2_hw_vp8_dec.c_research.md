# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu2_hw_vp8_dec.c

## Purpose
This file implements Rockchip VDPU2 VP8 stateless frame decoding. It maps `V4L2_CID_STATELESS_VP8_FRAME` metadata, probability tables, segmentation maps, DCT partitions, reference frames, and output buffers into VDPU2 registers.

## Important APIs/Data Structures
- `rockchip_vpu2_vp8_dec_run(struct hantro_ctx *ctx)` is the backend run callback.
- Static `struct hantro_reg` tables describe bitfield locations for DCT bases, loop filter levels, quantizers, DCT start bits, boolean decoder state, macroblock dimensions, and start/skip/filter flags.
- `cfg_lf()`, `cfg_qp()`, `cfg_parts()`, `cfg_tap()`, `cfg_ref()`, and `cfg_buffers()` isolate loop filter, quantization, partition layout, interpolation taps, reference addresses, and auxiliary/output buffers.
- `ctx->vp8_dec.prob_tbl` and `ctx->vp8_dec.segment_map` are coherent buffers prepared by the common VP8 Hantro code.

## Control Flow
The run path begins with `hantro_start_prepare_run()` and reads the VP8 frame control. Keyframes clear the segmentation map. `hantro_vp8_prob_update()` updates probability memory, then the codec reset callback is invoked to clear stale hardware state. The function writes frame type, endian, AXI, decode mode, skip/filter flags, macroblock dimensions, boolean decoder state, and version-dependent filtering flags. Helpers then program loop filter, quantizers, partition offsets/lengths, optional normal six-tap filters, references, probability table, segment map, and output frame address before starting decode through `vp8_dec_start_dec`.

## Dependencies
The file depends on Hantro register helpers, common VP8 probability/filter data, vb2 DMA access, V4L2 stateless VP8 controls, and the codec reset callback supplied by the selected `hantro_codec_ops`. It includes `hantro_g1_regs.h` for shared alignment constants such as `DEC_8190_ALIGN_MASK`.

## Integration Points
`rockchip_vpu_hw.c` wires this file into `HANTRO_MODE_VP8_DEC` for VDPU2 Rockchip variants. The common `hantro_vp8_dec_init()`/`exit()` functions allocate and release VP8 probability and segment-map buffers used here.

## Risks
The file comments note multi-instance corruption unless a soft reset is issued before every register program; removing or bypassing `ctx->codec_ops->reset(ctx)` is risky. Partition offset arithmetic mixes byte and bit alignment and depends on keyframe/non-keyframe first-part offsets. Reference lookup falls back to the destination frame when timestamps are missing, which preserves hardware safety but may hide bad userspace reference queues. Segment-map clearing is keyframe-specific.

## Test/Build Signals
Build coverage requires the VDPU2 VP8 backend to compile with common Hantro VP8 support. Runtime signals include clean keyframe and interframe decode, correct segmented quant/filter behavior, valid multi-instance decode after reset, and successful VDPU2 interrupt completion.
