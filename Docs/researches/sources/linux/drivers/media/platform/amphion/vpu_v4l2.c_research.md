# Research: sources/linux/drivers/media/platform/amphion/vpu_v4l2.c

## Purpose
`vpu_v4l2.c` implements common V4L2 mem2mem plumbing for Amphion VPU encoder and decoder instances. It manages file open/close, vb2 queue setup, buffer state, format sizing, m2m registration, streaming transitions, and generic buffer dispatch into codec-specific instance operations.

## Important APIs/Data Structures
- Public helpers include `vpu_v4l2_open()`, `vpu_v4l2_close()`, `vpu_add_func()`, `vpu_remove_func()`, `vpu_try_fmt_common()`, `vpu_process_output_buffer()`, and `vpu_process_capture_buffer()`.
- Buffer metadata is accessed through `struct vpu_vb2_buffer` using `vpu_set_buffer_state()`, `vpu_get_buffer_state()`, and `vpu_set_buffer_average_qp()`.
- The V4L2 mem2mem layer is represented by `struct v4l2_m2m_ops vpu_m2m_ops` and per-instance `inst->fh.m2m_ctx`.
- The vb2 implementation is `vpu_vb2_ops`, with queue setup, buffer initialization, preparation, finish, start/stop streaming, and queue callbacks.

## Control Flow
On open, the caller passes a preallocated `vpu_inst`. The function selects encoder or decoder function state, requests a VPU core, initializes the file handle, codec controls, mem2mem context, instance workqueue, and message FIFO. Queue initialization creates output and capture queues, mostly using DMA-contiguous memory, with vmalloc used for stream-buffer modes.

Format negotiation calls `vpu_try_fmt_common()`, which resolves the requested format through helper tables, clamps dimensions through resource helpers, calculates bytes-per-line and sizeimage, then writes the normalized multiplanar format back to userspace. During streaming, `start_streaming` registers the instance if needed, clears end-of-stream state, and calls the codec operation `start`. Queued buffers enter the m2m source or destination list, then both output and capture processors scan for idle buffers and call codec-specific `process_output` or `process_capture`. Stop streaming calls codec `stop`, returns all queued buffers with error, and resets output sequence numbers.

## Dependencies
This file depends on Linux V4L2, V4L2 events, V4L2 mem2mem, videobuf2 DMA-contig and vmalloc memory backends, runtime PM headers, and Amphion-local headers `vpu.h`, `vpu_core.h`, `vpu_msgs.h`, and `vpu_helpers.h`. It expects codec-specific operation tables exposed by encoder/decoder code and format/resource helpers in the local Amphion driver.

## Integration Points
- Encoder/decoder video nodes are registered by `vpu_add_func()`, which assigns fops/ioctl ops from `venc_get_*()` or `vdec_get_*()`.
- Core lifetime is tied to `vpu_request_core()`, `vpu_release_core()`, `vpu_inst_register()`, and `vpu_inst_unregister()`.
- Codec-specific behavior enters through `call_vop()` and `call_void_vop()` callbacks for controls, start/stop, process, frame-store, release, and queue-empty notifications.
- EOS and source-change events are queued through V4L2 event helpers for user-visible stream state changes.

## Risks
- The checked source snapshot contains duplicated text at function boundaries, including a repeated `u32 vpu_get_fmt_plane_size(...)` line, a repeated `static int vpu_vb2_queue_setup(...)` line, and a duplicated `struct vpu_func *func;` declaration in `vpu_v4l2_open()`. As shown, those are compile blockers.
- `vpu_m2m_job_ready()` always returns 0 and `device_run()` is empty, so scheduling is not driven by standard mem2mem jobs; correctness depends on direct processing in `vpu_vb2_buf_queue()` and firmware callbacks elsewhere.
- `vpu_vb2_buf_prepare()` marks a buffer as error for undersized planes but still returns 0; later paths must honor buffer state.
- `vpu_set_last_buffer_dequeued()` refuses to mark last buffer if the done list is non-empty, which is sensitive to queue timing.
- Error cleanup in open tears down file-handle state and drops the instance, but workqueue creation failure does not propagate unless FIFO init fails after a workqueue was allocated.

## Test/Build Signals
No build was run for this report. Compile validation should catch the duplicated declarations in this snapshot. Runtime test signals should include V4L2 mem2mem open/close, `VIDIOC_REQBUFS`, format negotiation for compressed and raw queues, stream on/off for both queues, EOS event delivery, average QP control update on capture completion, and buffer underflow/error return behavior.
