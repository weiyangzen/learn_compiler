# Research: sources/linux/drivers/media/platform/amphion/vdec.c

## Purpose

This file implements the V4L2 memory-to-memory decoder front end for the Amphion VPU driver. It exposes compressed-output and decoded-capture queues, negotiates decoder formats and controls, tracks decoder state, responds to firmware frame-store requests, and bridges generic VPU messages into decoder-specific buffer completion, dynamic resolution change, EOS, and abort behavior.

## Important APIs/Data Structures

- `vdec_formats[]` lists supported coded output formats and decoded capture formats, including tiled NV12 variants and compressed codecs such as H.264, HEVC, VC1, MPEG, JPEG, VP8, Spark, and RealVideo.
- `struct vdec_t` is the per-instance decoder private state. It holds `struct vpu_decode_params`, decoded sequence information, frame-store slots, MBI/DCP allocation state, counters, drain/EOS flags, and reset/source-change state.
- `struct vdec_frame_store_t` and `struct vdec_fs_info` track firmware frame-store slots and auxiliary decoder memory requested through `VPU_MSG_ID_FRAME_REQ` and released through `VPU_MSG_ID_FRAME_RELEASE`.
- `vdec_ioctl_ops`, `vdec_fops`, and `vdec_inst_ops` are the integration tables used by the V4L2 layer and generic VPU core.
- Public entry points are `vdec_get_ioctl_ops()` and `vdec_get_fops()` for video-device registration by the common V4L2 glue.

## Control Flow

- `vdec_open()` allocates `struct vpu_inst` plus `struct vdec_t`, installs `vdec_inst_ops`, selects `VPU_CORE_TYPE_DEC`, opens the common V4L2 instance, sets minimum buffer counts, and calls `vdec_init()` for default H.264 to NV12 tiled formats.
- Format ioctls flow through `vdec_enum_fmt()`, `vdec_try_fmt()`, `vdec_s_fmt_common()`, and `vdec_s_fmt()`. Output coded format updates `params.codec_format`; capture format updates `params.output_format` unless the firmware has fixed the format after a sequence header.
- Starting output streaming enters `vdec_start_session()`. If needed it calls `vdec_start()`, allocates user-data and stream buffers, initializes the firmware instance, sets decode parameters, sends `VPU_CMD_ID_START`, and transitions to `STARTED`/`ACTIVE`.
- Queued coded buffers are processed by `vdec_process_output()`: it checks state and stream-buffer space, copies the payload through `vpu_iface_input_frame()`, increments firmware frame count, and may trigger drain padding.
- Capture buffers are processed by `vdec_process_capture()`, which responds to firmware frame-store requests via `vdec_response_frame()` and removes the V4L2 destination buffer once it has been handed to firmware.
- Firmware events arrive through `vdec_event_notify()`. Sequence headers update crop, colorspace, profile/level controls, and fixed capture format; frame requests allocate/respond frame stores; frame release recycles frame stores; EOS and resolution-change paths notify V4L2 userspace.
- Stop/streamoff paths use `vdec_stop_session()`, `vdec_abort()`, and `vdec_stop()` to inject abort padding, reset stream-buffer state, clear slots, release auxiliary buffers, and return to `DEINIT` when appropriate.

## Dependencies

- Common Amphion headers and helpers: `vpu.h`, `vpu_defs.h`, `vpu_cmds.h`, `vpu_helpers.h`, `vpu_rpc.h`, and `vpu_v4l2.h`.
- Generic core services: `vpu_alloc_dma()`, `vpu_free_dma()`, `vpu_session_start/stop/abort/rst_buf/fill_timestamp`, and `vpu_iface_*` decoder hooks.
- V4L2/videobuf2/mem2mem APIs provide ioctl dispatch, queue state, event subscription, buffer metadata, and EOS/source-change signaling.
- Decoder behavior depends on firmware messages decoded by `vpu_msgs.c` and Malone decoder packing/unpacking in `vpu_malone.c` for i.MX8Q decode cores.

## Integration Points

- Common V4L2 registration consumes `vdec_get_ioctl_ops()` and `vdec_get_fops()` to expose the decoder video node.
- `vpu_msgs.c` calls `vdec_inst_ops` methods for `mem_request`, `get_one_frame`, `buf_done`, `event_notify`, `input_done`, and `stop_done` events.
- Firmware frame-store management crosses the V4L2 buffer model: capture buffers become firmware frame stores and are later returned when firmware releases or displays them.
- Dynamic resolution change integrates with V4L2 source-change events and `last_buffer_dequeued` handling so userspace can reconfigure capture buffers.
- Debugfs instance output calls `vdec_get_debug_info()` through the generic `get_debug_info` operation.

## Risks

- Decoder state transitions are subtle, especially `SEEK`, `DRAIN`, and dynamic resolution change. A bad transition can lose EOS, stall capture dequeue, or reject valid queued buffers.
- Frame-store slot reuse depends on matching physical luma addresses and maintaining `curr`/`pend` pointers. Incorrect slot cleanup risks returning the wrong V4L2 buffer or reusing firmware-owned memory.
- `vdec_process_output()` requires enough stream-buffer slack beyond payload size; underestimation can cause firmware overwrite or `-ENOMEM` backpressure.
- Abort and drain paths inject firmware padding scodes and reset stream-buffer pointers. Ordering mistakes can leave firmware waiting for EOS or consuming stale bitstream bytes.
- The file relies on common locks around V4L2 state; event callbacks that skip `vpu_inst_lock()` would race queue and state updates.

## Test/Build Signals

- Build signal: this file must compile with the Amphion driver and export `vdec_get_ioctl_ops()`/`vdec_get_fops()` without unresolved common VPU symbols.
- Runtime signal: `VIDIOC_QUERYCAP`, format enumeration, `S_FMT`/`G_FMT`, decoder commands, and EOS/source-change events exercise the V4L2 surface.
- Firmware signal: successful `SEQ_HDR_FOUND`, `FRAME_REQ`, `PIC_DECODED`, `DEC_DONE`, `FRAME_RELEASE`, and `PIC_EOS` messages should advance debug counters and return capture buffers.
- Debug signal: per-instance debugfs should show stream-buffer usage, frame-store slots, counters, colorspace, drain/EOS/source-change flags, and flow history.
