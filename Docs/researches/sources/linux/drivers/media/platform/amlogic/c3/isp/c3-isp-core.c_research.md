# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-core.c

## Purpose

This file implements the Amlogic C3 ISP core V4L2 subdevice. It models the central ISP processing block between the upstream MIPI adapter and three downstream resizer/capture paths, plus metadata pads for parameters and statistics. It owns core media bus format negotiation, ISP frame-size programming, Bayer phase offsets, stream propagation to the upstream source, and frame-sync event delivery.

## Important APIs/Data Structures

- `struct c3_isp_core_format_info` maps media bus codes to valid pads, Bayer phase offsets, and raw/YUV classification.
- `c3_isp_core_fmts[]` allows 10-bit and 12-bit Bayer inputs on the video sink, 16-bit Bayer outputs on the three video source pads, and YUV10 output on the three video source pads.
- `core_find_format_by_code()` and `core_find_format_by_index()` are the local format lookup helpers used by enumeration and format setting.
- `c3_isp_core_register()` creates a `v4l2_subdev` named `c3-isp-core` with six pads: video sink, params sink, stats source, and three video sources.
- `c3_isp_core_queue_sof()` publishes `V4L2_EVENT_FRAME_SYNC` on frame reset interrupts.

## Control Flow

- Registration initializes subdev ops, internal state ops, media entity operations, pad flags, and entity pads before registering the subdevice with the parent `v4l2_device`.
- `c3_isp_core_init_state()` seeds default sink RAW format, default source YUV format, and metadata formats on params/stats pads.
- `c3_isp_core_set_fmt()` routes sink-pad format changes through `c3_isp_core_set_sink_fmt()` and source-pad changes through `c3_isp_core_set_source_fmt()`, clamping sizes and synchronizing source dimensions to the sink.
- `c3_isp_core_enable_streams()` waits until all downstream capture starts are represented, resets frame sequence, programs input/frame/stat sizes, applies phase offsets, enables frame interrupts and core path routing, then enables the upstream subdevice stream.
- `c3_isp_core_disable_streams()` only tears down the upstream stream and hardware core path when the parent pipeline's start count reaches the final active stream.

## Dependencies

- Uses register offsets and field helpers from `c3-isp-regs.h`.
- Uses `struct c3_isp_device`, pad constants, image limits, and pipeline counters from `c3-isp-common.h`.
- Relies on V4L2 subdev state, media controller pad links, frame-sync events, and `v4l2_subdev_enable_streams()`/`disable_streams()`.
- Hardware register I/O is delegated to `c3_isp_write()` and `c3_isp_update_bits()` from the device file.

## Integration Points

- Upstream integration is via the remote pad connected to `C3_ISP_CORE_PAD_SINK_VIDEO`; stream enable is forwarded to that upstream subdevice.
- Downstream integration is through three video source pads connected to resizer subdevices, plus a stats source pad and params sink pad linked by `c3-isp-dev.c`.
- The params pad bypasses normal V4L2 link validation in `c3_isp_core_link_validate()` because it carries fixed metadata rather than image format.
- Frame-sync userspace subscribers receive SOF events through the subdev devnode when the top-level IRQ handler calls `c3_isp_core_queue_sof()`.

## Risks

- `c3_isp_core_cfg_format()` assumes the sink format code resolves to a valid format; invalid state setup would lead to dereferencing a null format descriptor.
- Stream start is tied to `pipe.start_count` and enabled video links; mismatches between capture device accounting and media links can prevent the core from starting.
- Bayer phase offsets drive BLC/WB/LNS/3A/demosaic programming, so adding formats without correct offsets would silently corrupt color interpretation.
- The code enables frame-end and frame-reset interrupts together with core routing; interrupt ordering affects stats, params, capture completion, and SOF event sequence numbers.

## Test/Build Signals

- Build signal: successful compilation requires `c3-isp-common.h` pad definitions, V4L2 subdev stream APIs, and every register macro referenced from `c3-isp-regs.h`.
- Media graph signal: `media-ctl -p` should show `c3-isp-core` with six pads and links to resizers, params, stats, and an upstream source.
- Format signal: `VIDIOC_SUBDEV_ENUM_MBUS_CODE` should expose RAW formats on the sink, RAW16/YUV on video sources, and `MEDIA_BUS_FMT_METADATA_FIXED` on metadata pads.
- Runtime signal: enabling all linked capture paths should program ISP sizes, start upstream streaming, and produce frame-sync events with increasing `frm_sequence`.
