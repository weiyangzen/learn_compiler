# Research: sources/linux/drivers/media/platform/verisilicon/hantro_v4l2.c

## Purpose
This file implements the Hantro VPU V4L2 mem2mem interface: device capabilities, format enumeration, TRY/S/G format handling, crop selection, encoder/decoder commands, videobuf2 queue operations, and stream start/stop lifecycle. It is the user-space ABI layer that turns V4L2 calls into `hantro_ctx` state and selects codec/postprocessor initialization paths.

## Important APIs/Data Structures
- `hantro_ioctl_ops`: exported `struct v4l2_ioctl_ops` table wired to querycap, enum formats/sizes, buffer ioctls, stream control, selections, and encoder/decoder commands.
- `hantro_queue_ops`: exported `struct vb2_ops` table for queue setup, buffer preparation/queueing, request completion, and streaming transitions.
- `hantro_get_default_fmt()`, `hantro_reset_raw_fmt()`, `hantro_reset_fmts()`, and `hantro_get_format_depth()` are exported helpers declared by `hantro_v4l2.h`.
- `hantro_ctx` fields are central: `src_fmt`, `dst_fmt`, `ref_fmt`, `vpu_src_fmt`, `vpu_dst_fmt`, `bit_depth`, `need_postproc`, `codec_ops`, `sequence_out`, and `sequence_cap`.
- Format policy is represented through `struct hantro_fmt` arrays from the active hardware variant, including codec mode, frame-size constraints, depth matching, and postprocessed formats.

## Control Flow
Format enumeration starts from `vidioc_enum_fmt_*()`, which filters raw versus coded formats according to encoder/decoder direction and optionally appends postprocessed capture formats. `hantro_try_fmt()` normalizes unsupported fourccs to defaults, applies frame-size constraints, fills raw multi-plane geometry, and adjusts decoded capture `sizeimage` for codec side data such as H.264, VP9, HEVC, or AV1 motion-vector areas.

`hantro_set_fmt_out()` and `hantro_set_fmt_cap()` wrap TRY format behavior with queue-busy checks, update `ctx->vpu_*_fmt`, propagate colorimetry to the peer queue, and reset dependent raw formats when the selected codec changes. Decoder OUTPUT changes tolerate dynamic resolution changes while streaming only if the coded pixel format is unchanged.

Streaming enters through `hantro_start_streaming()`. It updates mem2mem streaming state, resets per-queue sequence counters, selects `ctx->codec_ops` from the variant by codec mode, calls codec `init`, and optionally initializes postprocessing. `hantro_stop_streaming()` frees postprocessing/codec state for coded queues, returns queued buffers with error state, completes requests, updates mem2mem stop state, and queues EOS when appropriate.

## Dependencies
- Linux/V4L2 headers: interrupts, I/O, modules, runtime PM, videodev2, workqueues, controls, events, mem2mem, and videobuf2.
- Local driver interfaces from `hantro.h`, `hantro_hw.h`, and `hantro_v4l2.h`.
- Calls into codec/postprocessor helpers referenced from local headers, including motion-vector size helpers and postprocessor enum/init/free paths.
- Uses V4L2 mem2mem and request APIs for queue operations, command handling, and request completion.

## Integration Points
- Registered by the Hantro video device through `hantro_ioctl_ops` and `hantro_queue_ops`.
- Consumes variant-provided format tables, codec operation tables, postprocessor format tables, and postprocessor ops.
- Ties stateless codecs to V4L2 request behavior by setting `requires_requests` for slice/frame coded formats.
- Controls `VB2_V4L2_FL_SUPPORTS_M2M_HOLD_CAPTURE_BUF` for formats such as H.264 that need capture-buffer holding.
- EOS is integrated through `V4L2_EVENT_EOS`, encoder STOP/START commands, last-buffer handling, and stop-streaming transitions.

## Risks
- Format filtering is direction-sensitive; a wrong raw/coded classification can expose invalid fourccs or hide valid ones.
- Sizeimage adjustments for decoded motion-vector side data must match hardware layout or capture buffers can be undersized.
- Postprocessing depth matching allows downconversion but rejects mismatched native-depth formats; mistakes can break 10-bit workflows.
- Streaming init error paths must unwind codec/postprocessor allocations exactly once.
- Request completion is performed when returning queued buffers; missing it would leak request state to user space.
- Dynamic resolution behavior depends on allowing size changes but not coded pixel-format changes during decoder streaming.

## Test/Build Signals
- Kernel build should catch missing prototypes, incompatible callback signatures, and undefined codec/postprocessor helpers.
- V4L2 compliance should exercise querycap, enum formats/sizes, TRY/S/G format, selection, streamon/off, and mem2mem buffer lifecycle.
- Stateless decode tests should verify request-required formats reject non-request operation and still complete requests on errors.
- Runtime signals include successful EOS event delivery, correct `sizeimage` for decoded formats, no leaks on init failure, and no use-after-free on stream stop.
