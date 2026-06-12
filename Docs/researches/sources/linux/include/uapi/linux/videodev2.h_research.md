# Research: sources/linux/include/uapi/linux/videodev2.h

## Purpose

`videodev2.h` is the primary public Video4Linux2 UAPI header. It defines media device capabilities, buffer and streaming ioctls, pixel format identifiers, colorspace metadata, controls, tuner/audio/VBI/DV timing APIs, events, debugging ioctls, and buffer creation/removal contracts for userspace video applications and drivers.

## Important APIs/Data Structures

- Core helpers and enums: `v4l2_fourcc()`, `v4l2_fourcc_be()`, `enum v4l2_field`, `v4l2_buf_type`, `v4l2_memory`, `v4l2_colorspace`, `v4l2_xfer_func`, `v4l2_ycbcr_encoding`, `v4l2_hsv_encoding`, `v4l2_quantization`, and `v4l2_priority`.
- Device capability and format structs: `struct v4l2_capability`, `v4l2_pix_format`, `v4l2_fmtdesc`, frame size/interval enumeration structs, and extensive `V4L2_PIX_FMT_*`, `V4L2_SDR_FMT_*`, touch, and metadata fourcc definitions.
- Buffer and streaming structs: `v4l2_requestbuffers`, `v4l2_plane`, `v4l2_buffer`, `v4l2_exportbuffer`, `v4l2_create_buffers`, and `v4l2_remove_buffers`, with flags for mmap/userptr/dmabuf/request/cache/timestamp handling.
- Overlay, crop, and selection: `v4l2_framebuffer`, `v4l2_window`, `v4l2_cropcap`, `v4l2_crop`, and `v4l2_selection`.
- Video standards and timings: `v4l2_std_id`, `v4l2_standard`, `v4l2_bt_timings`, `v4l2_dv_timings`, and corresponding capability/enumeration structs.
- Controls: `v4l2_control`, `v4l2_ext_control`, `v4l2_ext_controls`, `v4l2_queryctrl`, `v4l2_query_ext_ctrl`, and `v4l2_querymenu`, including many compound codec-control pointer types from `v4l2-controls.h`.
- Tuner, audio, codec command, VBI, events, and debug structs: `v4l2_tuner`, `v4l2_frequency`, `v4l2_audio`, `v4l2_encoder_cmd`, `v4l2_decoder_cmd`, VBI payloads, `v4l2_event`, and debug register/chip info structs.
- Ioctl definitions: `VIDIOC_QUERYCAP` through `VIDIOC_REMOVE_BUFS`, plus `BASE_VIDIOC_PRIVATE` for private ranges.

## Control Flow

The common capture flow is capability query, format enumeration, format get/try/set, buffer request or creation, buffer query/mmap or dmabuf/userptr setup, queue buffers, `VIDIOC_STREAMON`, repeated dequeue/process/requeue, and `VIDIOC_STREAMOFF`. Output devices use a similar queueing model in the opposite direction. Control flow for formats and controls is explicitly query-driven: userspace enumerates supported formats, frame sizes, frame intervals, inputs/outputs, standards, controls, menus, and timings before selecting settings. Events are subscription-based and dequeued with `VIDIOC_DQEVENT`.

## Dependencies

The header includes system time structures for userspace, `<linux/compiler.h>`, `<linux/ioctl.h>`, `<linux/types.h>`, `<linux/v4l2-common.h>`, and `<linux/v4l2-controls.h>`. It depends on control payload structures for codec and HDR controls, and on ioctl encoding for the stable `VIDIOC_*` ABI.

## Integration Points

- Used by all V4L2 userspace applications, camera stacks, media frameworks, video encoders/decoders, SDR tools, and driver test programs.
- Integrates with media-controller APIs through capability flags and pad fields in DV timing enumeration.
- Integrates with dma-buf sharing through `V4L2_MEMORY_DMABUF` and `VIDIOC_EXPBUF`.
- Integrates with stateless codec controls through compound control pointers declared in `v4l2-controls.h`.
- The header comments explicitly require new ioctls to be supported in `drivers/media/v4l2-core/v4l2-compat-ioctl32.c`.

## Risks

This file is a very broad ABI surface, so layout, ioctl numbers, fourcc values, and reserved fields are compatibility-critical. Many structs require zeroed reserved fields for extension. Pointer-bearing unions differ between userspace and kernel context and require careful 32-bit compatibility handling. Buffer memory modes have different ownership and cache-coherency rules. Pixel format fourccs encode many vendor and compressed layouts; misinterpreting plane count, byte order, colorimetry, or packing can corrupt video output. Debug ioctls are explicitly experimental and should not be relied on by applications.

## Test/Build Signals

Signals include UAPI compile tests, 32-bit compat ioctl tests, V4L2 compliance runs, media driver selftests, and application-level capture/output smoke tests. Important runtime paths include `VIDIOC_QUERYCAP`, format enumeration/try/set, MMAP and DMABUF streaming, request API buffer association, event subscribe/dequeue, extended controls including compound controls, DV timing enumeration, and buffer create/remove. New ioctl additions should trigger compat-layer updates as the header reminder states.
