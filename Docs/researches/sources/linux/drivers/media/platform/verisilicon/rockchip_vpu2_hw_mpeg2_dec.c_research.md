# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu2_hw_mpeg2_dec.c

## Purpose
This file implements the Rockchip VDPU2 MPEG-2 stateless decoder run path. It translates V4L2 MPEG-2 sequence, picture, and quantisation controls into VDPU2 registers and DMA addresses.

## Important APIs/Data Structures
- `rockchip_vpu2_mpeg2_dec_run(struct hantro_ctx *ctx)` is the codec run callback.
- `rockchip_vpu2_mpeg2_dec_set_quantisation()` copies the V4L2 quantisation control into `ctx->mpeg2_dec.qtable` and writes its DMA address.
- `rockchip_vpu2_mpeg2_dec_set_buffers()` programs source stream, current output, forward references, and backward references.
- `struct v4l2_ctrl_mpeg2_sequence`, `struct v4l2_ctrl_mpeg2_picture`, and `struct v4l2_ctrl_mpeg2_quantisation` are the stateless control inputs.
- Local `VDPU_REG_*` macros describe the MPEG-2-relevant VDPU2 bitfields.

## Control Flow
The run function fetches the current source/destination buffers, calls `hantro_start_prepare_run()`, obtains MPEG-2 sequence and picture controls, and writes decoder setup registers for latency, stream length, MPEG-2 mode, endian behavior, AXI burst, interlace/field/picture type flags, macroblock dimensions, scan type, VLC/DCT options, and motion-vector f-code values. It then copies quantization tables and writes all required frame/reference DMA addresses before enabling decode in register 57.

## Dependencies
The implementation depends on Hantro core helpers for control lookup, MPEG-2 qtable copying, reference timestamp lookup, vb2 DMA addresses, and register IO. It includes V4L2 mem2mem and unaligned/bitfield Linux headers, though most register packing is done with local macros.

## Integration Points
`rockchip_vpu_hw.c` assigns this backend to `HANTRO_MODE_MPEG2_DEC` for VDPU2 Rockchip variants using `rk3399_vpu_codec_ops`. `hantro_mpeg2_dec_init()` and `hantro_mpeg2_dec_exit()` own the qtable buffer that this file fills and points hardware at.

## Risks
Field-picture handling is subtle: bottom fields add one aligned luma line to the output base, and forward references can point to either current or reference buffers depending on top/bottom sequencing. Missing reference timestamps fall back to the current frame, which avoids null DMA but can conceal reference tracking issues. The stream-start bit is fixed at zero, so callers must provide byte-aligned payloads as expected by this backend.

## Test/Build Signals
Build signals are successful compilation of the Rockchip Hantro VDPU2 MPEG-2 path. Runtime signals include correct I/P/B frame decoding, field-coded stream handling, quantization table use, and clean buffer completion from the VDPU2 interrupt handler.
