# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu2_hw_h264_dec.c

## Purpose
This file programs the Rockchip VDPU2 H.264 stateless decoder path for the Hantro VPU framework. Its exported entry point, `rockchip_vpu2_h264_dec_run()`, consumes V4L2 H.264 controls and queued vb2 buffers, writes VDPU2 registers, and starts hardware decode.

## Important APIs/Data Structures
- `rockchip_vpu2_h264_dec_run(struct hantro_ctx *ctx)` is the codec `run` callback wired by Rockchip variants.
- `set_params()`, `set_ref()`, and `set_buffers()` split hardware setup into stream/sequence parameters, decoded picture buffer metadata, and DMA address programming.
- `ctx->h264_dec.ctrls` provides SPS, PPS, and decode params prepared by `hantro_h264_dec_prepare_run()`.
- `ctx->h264_dec.reflists`, `dpb_longterm`, `dpb_valid`, and helper calls such as `hantro_h264_get_ref_nbr()` and `hantro_h264_get_ref_buf()` define the hardware reference lists.
- Local `VDPU_REG_*` macros encode register offsets and bitfields for H.264-specific VDPU2 registers.

## Control Flow
`rockchip_vpu2_h264_dec_run()` first calls `hantro_h264_dec_prepare_run(ctx)`, which validates and caches the stateless H.264 controls. It obtains the source buffer, writes general decoder mode, endian, stream length, picture flags, SPS/PPS fields, and H.264 decode params through `set_params()`. It then writes P/B reference list indices, reference numbers, long-term and valid masks, and DPB buffer addresses through `set_ref()`. Finally, `set_buffers()` writes source stream, destination frame, optional direct-motion-vector buffer, and the auxiliary H.264 private buffer address before `hantro_end_prepare_run()` and the decode enable bit.

## Dependencies
The file includes Linux scalar types, sorting support, V4L2 mem2mem declarations, and Hantro hardware/V4L2 headers. It depends on the broader Hantro core for vb2 buffer retrieval, H.264 control preparation, DPB address lookup, register IO helpers, macroblock sizing, and decoded-buffer address calculation.

## Integration Points
`rockchip_vpu_hw.c` assigns this run function to `HANTRO_MODE_H264_DEC` for VDPU2-class variants such as rk3328, rk3568, px30, and the rk3399 ops table, although rk3399 disables H.264 in its variant codec mask. The file relies on Hantro H.264 init/exit code to allocate and populate the auxiliary private buffer written to `VDPU_REG_QTABLE_BASE`.

## Risks
Register programming is tightly coupled to VDPU2 bit layout; incorrect bitfield macros can silently corrupt decode. Bottom-field handling adjusts both output and direct-MV offsets, so field-coded streams are a focused regression area. High-profile DMV sizing changes for monochrome and reference pictures depend on SPS profile/chroma data. The run function assumes `hantro_h264_dec_prepare_run()` fully populates `ctx->h264_dec.ctrls` and reference lists.

## Test/Build Signals
Build coverage comes from compiling the Hantro Rockchip media driver with H.264 stateless decode enabled. Runtime signals are successful V4L2 stateless H.264 decode on VDPU2 hardware, correct DPB reference behavior across P/B frames, and clean interrupt completion through the Rockchip VDPU2 IRQ path.
