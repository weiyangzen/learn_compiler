# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_vp8_if.c

## Purpose

This file implements the VP8 encoder backend for the MediaTek V4L2 encoder. It initializes VP8 firmware state, configures encoder parameters, allocates firmware-requested working buffers, triggers frame encode, composes VP8 frame tags/header/payload into the capture bitstream, and exports `venc_vp8_if`.

## Important APIs/Data Structures

- `struct venc_vp8_inst` stores the VP8 hardware register base, working buffers, allocation flag, frame count, temporal scalability mode, `venc_vpu_inst`, firmware VSI pointer, and encoder context.
- `struct venc_vp8_vsi` contains firmware-shared VP8 configuration and work-buffer descriptors.
- `enum venc_vp8_vpu_work_buf` names luma/chroma, MV, bitstream header, probability, rate-control, and RC code buffers.
- `vp8_enc_compose_one_frame()` combines hardware payload, firmware-generated header, and VP8 uncompressed frame tag.
- `vp8_enc_init`, `vp8_enc_encode`, `vp8_enc_set_param`, and `vp8_enc_deinit` implement `struct venc_common_if`.

## Control Flow

- Init allocates an instance, selects `IPI_VENC_VP8`, maps the VP8 encoder register base, initializes firmware, maps the returned VSI, and stores the backend handle.
- `VENC_SET_PARAM_ENC` writes input format, bitrate, visible/coded size, GOP size, framerate, and temporal scalability mode into the VSI, sends parameters to firmware, reallocates working buffers as needed, and writes their IOVA addresses back to firmware.
- Encode enables the IRQ, supports only `VENC_START_OPT_ENCODE_FRAME`, sends one frame command to firmware, waits for frame IRQ, composes the VP8 bitstream, sets keyframe state, then disables the IRQ.
- Deinit sends firmware deinit, frees allocated work buffers, and frees the instance.

## Dependencies

- Generic encoder interfaces and VPU wrapper from `venc_drv_if.h`, `venc_drv_base.h`, and `venc_vpu_if.h`.
- Encoder IRQ constants and wait helper from `mtk_vcodec_enc.h` and `mtk_vcodec_intr.h`.
- MediaTek firmware DM mapping for VPU-preallocated RC code buffers.
- MediaTek DMA allocation helpers for working buffers.

## Integration Points

- Selected by `venc_if_init()` for `V4L2_PIX_FMT_VP8`.
- Consumes frontend `venc_enc_param` from stream start and encode buffers from the mem2mem worker.
- Hardware writes payload and frame/header lengths to registers; firmware provides separate header data in a work buffer.
- `venc_done_result` returns encoded size and keyframe flag to the V4L2 capture buffer path.

## Risks

- VP8 bitstream composition uses `memmove()` within the capture buffer and must verify `bs_buf->size` against payload, header, and AC tag size.
- Only frame encode is supported; sequence-header requests are invalid for VP8.
- Temporal scalability mode must be set before full encode parameters or it is not reflected in the firmware config.
- RC code buffers are copied from VPU DM memory into AP DMA buffers; mapping failures or ABI changes can break rate control.
- Work-buffer freeing checks size rather than virtual address, so allocation state must remain consistent after partial failures.

## Test/Build Signals

- Build validates the backend vtable and VP8 register constants.
- Runtime VP8 tests should include key frames and inter frames, buffer-size boundary failures, temporal scalability setup, force-intra/GOP behavior through firmware parameters, and repeated stream restart.
- IRQ completion should produce `MTK_VENC_IRQ_STATUS_FRM` before bitstream composition.
