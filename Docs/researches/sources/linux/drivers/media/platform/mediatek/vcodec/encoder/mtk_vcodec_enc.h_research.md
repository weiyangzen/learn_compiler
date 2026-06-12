# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.h

## Purpose

This header declares the encoder frontend API, IRQ status register constants, and per-buffer metadata used by the MediaTek V4L2 mem2mem encoder implementation.

## Important APIs/Data Structures

- IRQ status bits identify SPS, PPS, frame completion, DRAM, pause, and switch interrupts.
- `MTK_VENC_IRQ_STATUS_OFFSET` and `MTK_VENC_IRQ_ACK_OFFSET` define register offsets used by the platform IRQ handler.
- `struct mtk_video_enc_buf` extends `struct v4l2_m2m_buffer` with queued parameter-change flags and a snapshot of `struct mtk_enc_params`.
- `mtk_venc_ioctl_ops` and `mtk_venc_m2m_ops` are exported operation tables.
- Helper declarations cover hardware locking, queue initialization, context release, controls setup, and default parameter setup.

## Control Flow

- VB2 source buffers use `struct mtk_video_enc_buf` so control changes can be applied at the right frame boundary.
- IRQ bits are read and acknowledged by `mtk_vcodec_enc_drv.c`, while encode code waits for completion through the common interrupt helper.
- Queue and control setup functions are called from file open and mem2mem context initialization.

## Dependencies

- Includes videobuf2 core and V4L2 mem2mem headers.
- Includes `mtk_vcodec_enc_drv.h` for context, device, and encoding parameter structures.
- Register constants must match MediaTek encoder hardware.

## Integration Points

- Shared between the platform driver, V4L2 frontend, and codec backends.
- `mtk_video_enc_buf` is the source queue `buf_struct_size` in `mtk_vcodec_enc_queue_init()`.
- IRQ status constants are used by H.264/VP8 backends to verify expected hardware completion events.

## Risks

- IRQ bit definitions are hardware ABI; wrong values cause false completion or missed errors.
- Per-buffer parameter snapshots depend on the buffer struct size being applied only to the output/source queue.
- `mtk_venc_lock()` and `mtk_venc_unlock()` expose a coarse hardware mutex; callers must keep critical sections balanced.

## Test/Build Signals

- Build catches mismatches between declared operation tables and definitions in `mtk_vcodec_enc.c`.
- Runtime IRQ tests should see expected SPS/PPS/frame bits for H.264 and frame bits for VP8.
- Control-change tests should verify queued buffers carry the parameter snapshot used later by the worker.
