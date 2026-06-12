# Research: sources/linux/drivers/media/platform/verisilicon/hantro_postproc.c

## Purpose
`hantro_postproc.c` implements postprocessor support for Hantro decoders. It decides when postprocessing is needed, allocates intermediate decode buffers, programs G1/G2 postprocessor/scaler output paths, exposes frame-size enumeration for G2 downscaling, and frees/reallocates postprocessor buffers.

## Important APIs/Data Structures
- `hantro_needs_postproc()` returns true for decoder contexts when forced by bitstream needs or the selected format is marked postprocessed.
- `hantro_g1_postproc_regs` maps G1 PP fields into generic `struct hantro_postproc_regs` descriptors.
- G1 enable/disable functions program pipeline mode, output format, dimensions, endian/swap/burst, and output base.
- G2 enable/disable functions program raster-scan or downscale output addresses, output bit depth/format, and `g2_out_rs_e`.
- `hantro_postproc_init()`, `hantro_postproc_free()`, `hantro_postproc_get_dec_buf_addr()`, and internal allocation helpers manage per-capture-buffer intermediate decode buffers.
- `hanto_postproc_enum_framesizes()` delegates to variant postprocessor frame-size enumeration when available.

## Control Flow
Before a decode run, `hantro_start_prepare_run()` or `hantro_end_prepare_run()` enables or disables postprocessing depending on variant timing. If enabled, codec output addresses use `hantro_get_dec_buf_addr()`, which routes decode output into an intermediate buffer from `ctx->postproc.dec_q[index]`. G1 postprocessing pipelines NV12 decoder output into formats such as YUYV. G2 postprocessing either writes raster-scan output to the capture buffer or configures downscaled output based on source/destination dimensions. Buffers are allocated at queue setup/init time and lazily reallocated if the required size grows.

## Dependencies
It depends on DMA mapping APIs, `hantro.h`, `hantro_hw.h`, G1/G2 register headers, and `hantro_v4l2.h` for format depth. Buffer sizing calls codec-specific MV/compression size helpers from `hantro_hw.h`.

## Integration Points
- `hantro.h` inline `hantro_get_dec_buf_addr()` calls `hantro_postproc_get_dec_buf_addr()`.
- `hantro_drv.c` prepare helpers call `hantro_postproc_enable()`/`disable()`.
- Codec output address programming indirectly depends on postprocessor state.
- Variant descriptors select `hantro_g1_postproc_ops` or `hantro_g2_postproc_ops`.

## Risks
- G1 `input_height_ext` writes `MB_HEIGHT(ctx->dst_fmt.height >> 8)`, which looks different from width handling and may be a precedence/argument bug worth auditing.
- Intermediate buffer sizing must match codec layout exactly; undersizing can corrupt DMA output, especially for H.264/HEVC/VP9 motion vectors and HEVC compression.
- G2 downscale chroma address uses `chroma_offset >> down_scale`, while `down_scale` is a ratio-like value from width division; this should be validated against hardware expectations.
- Lazy reallocation returns DMA address zero on allocation failure, and callers must handle that as an invalid decode buffer address.

## Test/Build Signals
- Build validates G1/G2 postprocessor descriptors and format-depth helpers.
- Runtime tests should cover raw and postprocessed formats, G1 YUYV output, G2 raster-scan output, G2 downscale enumeration/indexes, bit-depth conversion for 8/10-bit decode, and buffer reallocation after resolution changes.
