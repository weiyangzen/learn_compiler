# Research: sources/linux/drivers/media/platform/verisilicon/hantro.h

## Purpose
`hantro.h` is the central private driver header for the Verisilicon/Hantro VPU media driver. It defines the shared device, context, format, media-entity, register, and post-processing abstractions used by the encoder/decoder implementation files in this subset.

## Important APIs/Data Structures
- Codec capability flags (`HANTRO_JPEG_ENCODER`, `HANTRO_MPEG2_DECODER`, `HANTRO_VP8_DECODER`, `HANTRO_H264_DECODER`, `HANTRO_HEVC_DECODER`, `HANTRO_VP9_DECODER`, `HANTRO_AV1_DECODER`) split encoder and decoder bits.
- `struct hantro_variant` describes hardware-specific register offsets, supported formats, codec ops, postprocessor ops, IRQs, clocks, register ranges, and feature quirks such as `double_buffer`, `legacy_regs`, and `late_postproc`.
- `enum hantro_codec_mode` maps raw V4L2 formats to logical codec modes.
- `struct hantro_dev` stores global VPU state: V4L2/mem2mem/media devices, encoder/decoder video nodes, platform resources, MMIO bases, clocks/resets, locks, variant data, and watchdog work.
- `struct hantro_ctx` stores one open V4L2 instance: file handle, source/capture formats, controls, bit depth, postprocessor state, and a union of codec-specific hardware contexts.
- `struct hantro_fmt`, `struct hantro_reg`, `struct hantro_postproc_regs`, and `struct hantro_decoded_buffer` provide format metadata, generic bitfield descriptions, postprocessor register maps, and capture-buffer metadata for VP9/AV1 reference reuse.
- Inline MMIO helpers (`vepu_write*`, `vdpu_write*`, `hantro_reg_write*`, `hantro_write_addr`) centralize register access and debug logging.

## Control Flow
This header does not execute jobs itself, but it defines the control surface used by `hantro_drv.c` and codec files. File handles are converted to `hantro_ctx` with `file_to_ctx()`. Mem2mem queues expose current source/destination buffers through `hantro_get_src_buf()` and `hantro_get_dst_buf()`. Codec code uses `hantro_get_dec_buf_addr()` to select either the capture buffer or an intermediate postprocessor decode buffer before programming hardware addresses.

## Dependencies
It depends on Linux platform, V4L2, V4L2 controls, V4L2 mem2mem, videobuf2 DMA-contig, and local `hantro_hw.h`. Its structs embed media-controller and V4L2 types, so changes here can ripple through both driver registration and codec programming.

## Integration Points
- `hantro_drv.c` consumes `hantro_dev`, `hantro_ctx`, `hantro_variant`, controls, queue helpers, and watchdog declarations.
- Codec implementation files consume the codec-specific union members and register helpers.
- Postprocessing uses `hantro_needs_postproc()`, `hantro_postproc_*()`, `hantro_postproc_get_dec_buf_addr()`, and `struct hantro_postproc_ctx`.
- Variant files outside this subset instantiate `struct hantro_variant` and provide format/ops tables referenced by `hantro_drv.c`.

## Risks
- `hantro_write_addr()` truncates DMA addresses to 32 bits; this matches the driver-wide 32-bit DMA mask but is a hard limitation.
- `vdpu_read_mask()` performs read-modify-write logic; concurrent register access must remain serialized by job execution and hardware ownership.
- `struct hantro_ctx` stores codec-specific state in a union, so codec mode selection and format reset paths must keep the active union member consistent.
- `hanto_postproc_enum_framesizes` is declared with a likely typo in the function name; call sites must match this spelling.

## Test/Build Signals
- Header compile coverage comes from every Hantro codec object. Missing declarations, struct layout changes, or incompatible local helper signatures should fail kernel builds of the Hantro driver.
- Runtime signals are indirect: V4L2 mem2mem queue operation, codec requests, postprocessor routing, and register debug output controlled by the `hantro_debug` module parameter.
