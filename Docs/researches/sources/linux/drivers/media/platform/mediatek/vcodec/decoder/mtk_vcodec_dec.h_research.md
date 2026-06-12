# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.h

## Purpose
`mtk_vcodec_dec.h` declares common decoder constants, buffer structures, exported decoder operation tables, platform data symbols, and shared helper prototypes.

## Important APIs/Data Structures
- Dimension and capability constants define default/min/max coded sizes and 4K limits.
- `MTK_VDEC_IRQ_STATUS_DEC_SUCCESS` is the decoder interrupt success bit.
- `struct vdec_fb` describes decoded frame Y/C memory and status.
- `struct mtk_video_dec_buf` extends V4L2 M2M buffers with capture tracking flags, error state, and either frame-buffer or bitstream-buffer metadata.
- Externs expose `mtk_vdec_ioctl_ops`, `mtk_vdec_m2m_ops`, `mtk_vcodec_media_ops`, and platform data records.
- Shared prototypes cover locking, queue init, default params, release, and vb2 ops.

## Control Flow
The header is included by platform, common, stateful, stateless, PM, and hardware files. Per-buffer state is updated as buffers move between userspace, vb2, codec reference lists, and display/free queues.

## Dependencies
It depends on videobuf2 core, V4L2 mem2mem, and `mtk_vcodec_dec_drv.h`.

## Integration Points
Stateful and stateless implementations fill the exported `mtk_vcodec_dec_pdata` records declared here. The platform driver uses exported ioctl/M2M ops when registering the video device.

## Risks
`mtk_video_dec_buf` state flags are used by multiple queueing paths and workers; inconsistent updates can leak buffers, double-complete buffers, or lose reference frames. Constants must remain aligned with firmware and hardware limitations.

## Test/Build Signals
Link success validates that all extern platform data and operation tables are defined. Runtime signals are sane buffer state transitions and successful IRQ success-bit handling.
