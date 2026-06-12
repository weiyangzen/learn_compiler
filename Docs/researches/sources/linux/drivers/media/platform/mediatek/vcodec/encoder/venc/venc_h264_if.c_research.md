# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_h264_if.c

## Purpose

This file implements the H.264 encoder backend for the MediaTek V4L2 encoder. It initializes H.264 firmware state, configures encoder parameters, allocates firmware-requested working buffers, encodes SPS/PPS and frames, handles prepended headers and skipped frames, waits for hardware interrupts, and exports `venc_h264_if`.

## Important APIs/Data Structures

- `struct venc_h264_inst` is the AP-side H.264 instance with hardware base, working buffers, PPS buffer, frame counters, prepend-header flag, `venc_vpu_inst`, VSI pointers, and encoder context.
- `struct venc_h264_vsi` and `struct venc_h264_vsi_34` are firmware-shared configuration/work-buffer layouts for 32-bit and 34-bit IOVA modes.
- `enum venc_h264_vpu_work_buf` names firmware-requested buffers such as RC info/code, reconstructed/reference planes, MV buffers, and skip-frame buffer.
- `enum venc_h264_bs_mode` selects SPS, PPS, or frame encode firmware operations.
- `h264_enc_init`, `h264_enc_encode`, `h264_enc_set_param`, and `h264_enc_deinit` implement `struct venc_common_if`.

## Control Flow

- Init allocates `venc_h264_inst`, selects SCP or VPU IPI ID depending on extended messaging, maps the H.264 register base, initializes firmware, maps the returned VSI as 32-bit or 34-bit, and stores the handle.
- `VENC_SET_PARAM_ENC` copies V4L2-derived parameters into the VSI, sends them to firmware, frees old work buffers if present, then allocates all firmware-requested work buffers and writes their IOVA addresses back into the VSI.
- Header encode sends SPS and PPS firmware commands separately, waits for corresponding IRQ bits, reads bitstream byte count, and concatenates PPS into the output buffer.
- Frame encode builds `venc_frame_info`, sends `H264_BS_MODE_FRAME`, handles firmware skip-frame state without waiting for hardware, otherwise waits for frame IRQ and reads encoded size.
- If prepend-header mode is set, encode writes SPS/PPS, inserts filler for 128-byte alignment, then encodes the frame into the remaining output buffer.
- Deinit sends firmware deinit, frees work buffers, and frees the instance.

## Dependencies

- Generic encoder dispatch and structs from `venc_drv_base.h`, `venc_drv_if.h`, and `venc_vpu_if.h`.
- Hardware IRQ constants and wait helpers from `mtk_vcodec_enc.h` and `mtk_vcodec_intr.h`.
- Firmware DM address mapping for VPU-preallocated RC/skip buffers.
- MediaTek DMA memory allocation helpers for working buffers and PPS buffer.

## Integration Points

- Selected by `venc_if_init()` for `V4L2_PIX_FMT_H264`.
- Receives frontend parameters from `mtk_venc_set_param()` and per-frame encode requests from `mtk_venc_worker()`.
- Uses `ctx->dev->venc_pdata` flags to select extended messages and 34-bit IOVA.
- Emits `venc_done_result` back to the mem2mem worker, including keyframe state and bitstream size.

## Risks

- Work-buffer layout and sizes are firmware-provided; AP allocation and VSI IOVA writes must match firmware ABI exactly.
- Skip-frame handling copies from firmware-owned memory into the output bitstream and bypasses hardware IRQ wait; stale size/state would corrupt output.
- Prepended header mode computes filler and output-buffer offsets manually, so undersized capture buffers can fail or overrun if calculations drift.
- `VENC_SET_PARAM_FORCE_INTRA`, GOP, and intra-period reset frame counters; incorrect reset semantics can affect keyframe cadence.
- Unsupported H.264 profiles/levels return fallback values or zero in some paths, requiring frontend control ranges to constrain userspace.

## Test/Build Signals

- Build validates both 32-bit and 34-bit VSI layouts and backend vtable export.
- Runtime tests should cover SPS/PPS-only output, joined header mode, separate header mode, normal frame encode, forced keyframe, GOP/intra changes, skip-frame cases, and 34-bit IOVA platforms.
- IRQ status must be SPS for SPS, PPS for PPS, and FRM for frame encode.
