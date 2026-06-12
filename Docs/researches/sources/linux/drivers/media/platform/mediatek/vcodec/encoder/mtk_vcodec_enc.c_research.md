# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.c

## Purpose

This file implements the MediaTek V4L2 mem2mem encoder frontend. It handles V4L2 controls, format negotiation, buffer queue setup, stream start/stop, flush commands, mem2mem job scheduling, encode worker execution, and the bridge from V4L2 buffers to `venc_if_*` codec backend calls.

## Important APIs/Data Structures

- `mtk_venc_ioctl_ops` exposes stream, buffer, format, selection, parameter, event, and encoder-command ioctls.
- `mtk_venc_m2m_ops` provides mem2mem `device_run`, `job_ready`, and `job_abort` callbacks.
- `mtk_venc_vb2_ops` defines VB2 queue setup, buffer preparation, queueing, stream start/stop, and output validation.
- `struct mtk_video_enc_buf` stores per-source-buffer parameter changes captured when a buffer is queued.
- `mtk_vcodec_enc_ctrls_setup()` creates bitrate, rate control, H.264, VP8, and force-keyframe controls.
- `mtk_venc_worker()` performs actual frame encode work on the ordered encoder workqueue.

## Control Flow

- Format ioctls select supported capture/output formats, clamp and align output dimensions, compute plane sizes, and initialize the backend when capture format is set from the free state.
- Control updates modify `ctx->enc_params` and set `ctx->param_change`; buffer queueing snapshots those changes into the queued source buffer.
- Stream start waits until both queues are streaming, then sends `VENC_SET_PARAM_ENC`; H.264 joined-header mode also requests prepended headers and transitions through header state.
- `device_run` emits a separate H.264 header buffer when needed, applies pending per-buffer parameter changes, and queues `mtk_venc_worker()`.
- The worker removes one destination and one source buffer, handles the synthetic flush source buffer by returning a zero-payload LAST capture buffer, otherwise builds DMA input/output descriptors and calls `venc_if_encode()`.
- Stream stop drains queued buffers with error state, handles in-progress flush state, and deinitializes the backend once both queues have stopped.

## Dependencies

- V4L2 mem2mem, videobuf2 DMA-contig, controls, events, and format helpers.
- Encoder backend API from `venc_drv_if.h`.
- Platform/context definitions and logging from `mtk_vcodec_enc.h` and `mtk_vcodec_enc_drv.h`.
- Runtime PM and hardware power transitions are delegated through `venc_if_encode()`.

## Integration Points

- Called by the video device registered in `mtk_vcodec_enc_drv.c`.
- Converts V4L2-visible formats and controls into `struct venc_enc_param`, `struct venc_frm_buf`, and `struct venc_done_result`.
- The flush path integrates V4L2 `V4L2_ENC_CMD_STOP/START` with mem2mem scheduling through `empty_flush_buf`.
- Uses `ctx->state` to coordinate frontend lifecycle with backend initialization, header emission, abort, and free states.

## Risks

- `mtk_venc_worker()` intentionally avoids `dev_mutex` because streamoff can wait for job completion while holding it; concurrent ioctl/worker behavior must remain race-safe.
- Header-generation paths can remove a destination buffer before normal frame encode, so scheduling and missing-destination handling are delicate.
- Parameter-change errors mark the context aborted; subsequent qbuf/dqbuf/cmd calls return `-EIO`.
- Plane-size and alignment calculations must match backend and hardware expectations for NV12/NV21/YUV420/YVU420.
- Flush completion depends on userspace dequeuing the zero-payload LAST capture buffer or streamoff clearing the state.

## Test/Build Signals

- Build validates ioctl/m2m operation tables against V4L2 APIs and backend declarations.
- V4L2 compliance should exercise format enumeration, try/set/get format, selections, controls, streamon/off, encoder STOP/START, and buffer lifecycle.
- Runtime encode tests should cover H.264 separate and joined headers, VP8 encode, per-buffer bitrate/framerate/GOP/keyframe changes, flush while streaming, and abort recovery via streamoff.
