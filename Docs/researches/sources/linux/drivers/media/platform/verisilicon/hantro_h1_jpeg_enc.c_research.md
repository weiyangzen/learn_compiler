# Research: sources/linux/drivers/media/platform/verisilicon/hantro_h1_jpeg_enc.c

## Purpose
`hantro_h1_jpeg_enc.c` programs the H1 encoder block for JPEG encoding. It assembles the software JPEG header, programs input/output DMA buffers, writes hardware-ordered quantization tables, configures source image geometry, and starts an intra JPEG encode job.

## Important APIs/Data Structures
- `hantro_h1_jpeg_enc_run(struct hantro_ctx *ctx)` is the exported H1 JPEG run function.
- `hantro_h1_jpeg_enc_done(struct hantro_ctx *ctx)` reads hardware byte count and sets the capture buffer payload size.
- `hantro_h1_set_src_img_ctrl()` programs input row length, crop overfill, and source pixel format.
- `hantro_h1_jpeg_enc_set_buffers()` writes output stream address after the JPEG header, output limit, and one to three input plane addresses.
- `hantro_h1_jpeg_enc_set_qtable()` writes luma and chroma quantization tables in contiguous 16-register blocks.
- Uses `struct hantro_jpeg_ctx` from `hantro_jpeg.h` for header assembly and hardware quant tables.

## Control Flow
The run function obtains current source/destination buffers, applies request controls, builds a `hantro_jpeg_ctx` using destination virtual address, destination dimensions, and `ctx->jpeg_quality`, then calls `hantro_jpeg_header_assemble()` to write the header into the capture buffer. It switches the encoder to JPEG mode, programs source geometry, buffers, and quant tables, writes AXI swap/burst settings with an ordered write, composes final encoder control with macroblock dimensions and enable bit, completes request handling, and starts the encoder. The done callback reads `H1_REG_STR_BUF_LIMIT`, converts bits to bytes, and adds the fixed header size to the capture payload.

## Dependencies
It depends on V4L2 mem2mem/videobuf2, `hantro_jpeg.h`, `hantro.h`, `hantro_v4l2.h`, `hantro_hw.h`, and `hantro_h1_regs.h`. It requires capture buffers to be CPU-mapped because the software writes the JPEG header before hardware writes the entropy stream.

## Integration Points
- JPEG quality is set through `V4L2_CID_JPEG_COMPRESSION_QUALITY` in `hantro_drv.c`.
- Format negotiation must set `ctx->vpu_dst_fmt->header_size` to `JPEG_HEADER_SIZE`.
- Encoder IRQ completion should invoke `.done` so buffer payload reflects actual encoded size.
- The source format's `enc_fmt` value comes from `struct hantro_fmt`.

## Risks
- `hantro_h1_jpeg_enc_set_buffers()` subtracts header size from output plane size; too-small buffers warn and set a zero limit, leading to encode failure/truncation.
- Header assembly writes directly to `vb2_plane_vaddr()`, so destination queue memory attributes must allow kernel mapping for encoder capture buffers.
- Quantization register writes must remain split into two contiguous loops; the comment explicitly warns against collapsing them.
- Payload length uses `H1_REG_STR_BUF_LIMIT / 8`; if hardware semantics differ by variant, done accounting would be wrong.

## Test/Build Signals
- Build requires H1 register macros and JPEG helper symbols.
- Runtime tests should encode supported single-, two-, and three-plane YUV formats, varying JPEG quality and cropped selection sizes, and verify output JPEG headers, dimensions, quantization behavior, and payload length.
