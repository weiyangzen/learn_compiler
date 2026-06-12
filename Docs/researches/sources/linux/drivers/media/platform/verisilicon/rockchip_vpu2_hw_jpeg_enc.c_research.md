# Research: sources/linux/drivers/media/platform/verisilicon/rockchip_vpu2_hw_jpeg_enc.c

## Purpose
This file implements the Rockchip VEPU2 JPEG baseline encoder backend for Hantro. It assembles the JPEG header in the destination buffer, programs source/destination DMA addresses and quantization tables, starts encoding, and records the final payload length.

## Important APIs/Data Structures
- `rockchip_vpu2_jpeg_enc_run(struct hantro_ctx *ctx)` is the encoder run callback.
- `rockchip_vpu2_jpeg_enc_done(struct hantro_ctx *ctx)` reads the hardware bit count and updates the destination vb2 payload.
- `struct hantro_jpeg_ctx` carries output header buffer, image dimensions, quality, and hardware-ordered luma/chroma quantization tables.
- `rockchip_vpu2_set_src_img_ctrl()` writes crop/overfill and input pixel format registers.
- `rockchip_vpu2_jpeg_enc_set_buffers()` maps one-, two-, or three-plane source formats and places compressed output after `header_size`.
- `rockchip_vpu2_jpeg_enc_set_qtable()` writes 16 big-endian words each for luma and chroma tables in required contiguous blocks.

## Control Flow
The run path starts with `hantro_start_prepare_run()`, fetches source and destination buffers, assembles a JPEG header using `hantro_jpeg_header_assemble()`, switches the VEPU to JPEG mode, then writes source image control, buffer addresses, quantization tables, endian settings, AXI burst length, macroblock dimensions, and encoder enable. `hantro_end_prepare_run()` is called immediately before the final start-register write. Completion reads `VEPU_REG_STR_BUF_LIMIT`, converts the hardware bit count to bytes, and adds the fixed JPEG header size to the vb2 payload.

## Dependencies
The file depends on `hantro_jpeg.h` for header and table assembly, Hantro core headers for context/format data, V4L2 mem2mem/vb2 helpers, `get_unaligned_be32()`, and `rockchip_vpu2_regs.h` for VEPU2 register offsets and bitfields.

## Integration Points
`rockchip_vpu_hw.c` wires this run/done pair into `HANTRO_MODE_JPEG_ENC` for VDPU2/VEPU2 Rockchip variants such as rk3399, rk3568 VEPU, and px30. The output format entry in the Rockchip format table provides `JPEG_HEADER_SIZE`, while the source format table provides `enc_fmt` values consumed by `VEPU_REG_IN_IMG_CTRL_FMT()`.

## Risks
Destination buffer sizing is guarded with `WARN_ON`, but an undersized buffer still results in a zero stream limit after the header check. Quantization registers must be written in two contiguous loops; reordering them is explicitly unsafe. Horizontal crop overfill is divided by four, so callers must preserve the four-pixel alignment expected by the comments. Missing destination CPU mapping for the header returns `-ENOMEM`.

## Test/Build Signals
Build coverage requires `rockchip_vpu2_regs.h`, JPEG helpers, and Hantro symbols to compile together. Runtime signals include valid baseline JPEG files with correct headers, payload size matching `header_size + encoded_bytes`, and successful encode interrupts through the VEPU2 IRQ handler.
