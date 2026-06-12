# Research: sources/linux/drivers/media/platform/verisilicon/hantro_hw.h

## Purpose
`hantro_hw.h` is the shared hardware-facing header for Hantro codec implementations. It declares codec-specific hardware contexts, auxiliary buffer types, variant symbols, codec/postprocessor ops, exported run/init/exit helpers, and buffer-size/layout helper functions.

## Important APIs/Data Structures
- Format and alignment constants define macroblock sizes, supported frame-size limits, DPB/reference limits, postprocessor buffer counts, and HEVC compression block sizes.
- `struct hantro_aux_buf` wraps CPU pointer, DMA address, size, and DMA attributes for coherent or attrs-based auxiliary buffers.
- Codec contexts include `hantro_h264_dec_hw_ctx`, `hantro_hevc_dec_hw_ctx`, `hantro_mpeg2_dec_hw_ctx`, `hantro_vp8_dec_hw_ctx`, `hantro_vp9_dec_hw_ctx`, and `hantro_av1_dec_hw_ctx`.
- `struct hantro_codec_ops` defines per-codec `init`, `exit`, `run`, `done`, and `reset` callbacks used by the driver core.
- `struct hantro_postproc_ops` defines optional postprocessor enable/disable/frame-size enumeration hooks.
- Inline helpers compute VP9/H.264/HEVC/AV1 motion-vector and HEVC compressed-buffer sizes.
- Extern declarations expose variant descriptors and codec functions implemented across Hantro source files.

## Control Flow
This header is declarative, but it shapes runtime flow: `hantro_drv.c` invokes `struct hantro_codec_ops`, codec run files fill the context structs declared here, and postprocessor allocation code uses the inline size helpers to size intermediate decode buffers.

## Dependencies
It depends on Linux interrupt and V4L2 control headers, V4L2 VP9 helpers, videobuf2, and local AV1 probability/film-grain headers. It is included by most files in this subset.

## Integration Points
- Driver registration consumes extern variant descriptors selected by OF compatible strings.
- G1/G2/H1 codec files implement the declared run/done/reset/init/exit functions.
- `hantro.h` embeds these codec contexts in `struct hantro_ctx`.
- Postprocessor allocation depends on the motion-vector/compression size helpers.

## Risks
- Many structures mirror hardware memory layouts or state machines; field order/size changes can affect code that assumes embedded layout, especially `struct hantro_decoded_buffer` from `hantro.h` and VP9 probability/counter data outside this header.
- `hantro_h264_mv_size()` uses `MB_WIDTH(width) * MB_WIDTH(height)`, which looks suspicious because height normally uses `MB_HEIGHT`; this may be intentional legacy behavior or a latent size bug worth auditing.
- Extern declarations can hide missing object selection until specific Kconfig combinations are built.
- Buffer-size helpers must remain synchronized with register address offsets programmed in G2/G1 codec files.

## Test/Build Signals
- Full Hantro kernel builds across Rockchip/NXP/Sunxi/STM32/Microchip configs validate symbol availability.
- Runtime signals are codec-specific: successful init/exit allocation paths, no undersized postprocessor buffers, and valid reference-buffer layout for H.264/HEVC/VP9/AV1.
