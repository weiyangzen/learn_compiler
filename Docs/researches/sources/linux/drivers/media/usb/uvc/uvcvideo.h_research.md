# Research: sources/linux/drivers/media/usb/uvc/uvcvideo.h

## Purpose

This header is the internal contract for the Linux UVC driver. It defines driver constants, quirk flags, entity/control/stream/buffer/device structures, logging helpers, and function prototypes shared by the UVC parser, control, V4L2, queue, metadata, status, debugfs, and video transport files.

## Important APIs/Data Structures

- Entity macros such as `UVC_ENTITY_TYPE()`, `UVC_ENTITY_IS_UNIT()`, `UVC_ENTITY_IS_TERM()`, `UVC_ENTITY_IS_ITERM()`, and `UVC_ENTITY_IS_OTERM()` encode the UVC unit/terminal type model.
- Quirk flags include status interval correction, probe/minmax handling, bandwidth fixes, no-FID streams, autosuspend wakeups, invalid SOF handling, MJPEG no-EOF recovery, and Microsoft XU metadata.
- Control structures include `struct uvc_control_info`, `struct uvc_control_mapping`, and `struct uvc_control`, tying UVC selectors and payload bits to V4L2 control IDs and conversion callbacks.
- Topology structures include `struct uvc_entity` and `struct uvc_video_chain`, representing descriptors, media-controller entities, selector/processing units, and control locking.
- Streaming structures include `struct uvc_format`, `struct uvc_frame`, `struct uvc_streaming_header`, `struct uvc_buffer`, `struct uvc_video_queue`, `struct uvc_urb`, and `struct uvc_streaming`.
- Device/file structures include `struct uvc_device`, `struct uvc_status`, `struct uvc_fh`, and inline `to_uvc_fh()`.
- Prototypes expose internal subsystem boundaries for queues, V4L2 ops, media-controller registration, video transport, metadata, status, PM, controls, utility functions, quirks, and debugfs.

## Control Flow

- Parsed USB descriptors populate `struct uvc_device` lists of entities, chains, and streams. Streams reference a chain and carry the current negotiated format, frame, and streaming control.
- Opened V4L2 files are represented by `struct uvc_fh`, which attaches per-file V4L2 state to a chain and stream and tracks pending asynchronous controls.
- Streaming uses `struct uvc_video_queue` for vb2 buffers, `irqqueue` for completion-context buffer selection, `struct uvc_urb` for USB transfers, and per-stream decode callbacks selected at video initialization.
- Status handling uses `struct uvc_status` as the interrupt payload buffer and `struct uvc_ctrl_work` inside `struct uvc_device` for deferred control-change processing.
- Control APIs stage changes through `uvc_ctrl_begin()`, `uvc_ctrl_set()`, `uvc_ctrl_commit()` or `uvc_ctrl_rollback()`, while direct extension-unit queries use `uvc_xu_ctrl_query()`.
- Debugging and warnings flow through `uvc_dbg()`, `uvc_dbg_cont()`, and `uvc_warn_once()`, controlled by module parameters declared as externs.

## Dependencies

- Kernel USB, input, workqueue, atomic, poll, and video UAPI headers.
- V4L2 and media-controller headers for `v4l2_device`, `v4l2_fh`, `v4l2_event`, `video_device`, media pads/entities, and videobuf2 integration.
- Public UVC UAPI from `<linux/uvcvideo.h>` and USB Video Class definitions from `<linux/usb/video.h>`.
- Compile-time feature flags such as `CONFIG_MEDIA_CONTROLLER` and optional implementation files that provide the declared functions.

## Integration Points

- `uvc_v4l2.c` consumes `struct uvc_fh`, `uvc_ioctl_ops`, `uvc_fops`, control APIs, PM helpers, and video negotiation prototypes.
- `uvc_video.c` consumes streaming, queue, URB, clock, statistics, and metadata structures.
- `uvc_status.c` consumes status payload definitions, device status fields, chain/entity/control structures, and control event prototypes.
- Descriptor parsing and registration code outside this work item fills the structures and calls the declared initialization/register/cleanup functions.
- Media-controller support embeds `struct media_device`, `struct media_pad`, and `struct v4l2_subdev` fields directly in UVC structures when enabled.

## Risks

- This header is a shared ABI inside the driver. Layout changes to `struct uvc_streaming`, `struct uvc_device`, or `struct uvc_buffer` can affect completion context, queue handling, PM, and V4L2 file paths simultaneously.
- Many structure fields have implicit locking rules, such as `ctrl_mutex`, `queue.mutex`, `queue.irqlock`, `status_lock`, and `clock.lock`; the header documents only some locks inline.
- Quirk bits are global behavior switches. Reusing a bit or changing meaning can silently alter device-specific workarounds across multiple files.
- Packed status structures and metadata formats must match UVC/UAPI byte layouts; padding or type changes would break USB parsing or userspace metadata.
- The deprecated non-kernel include guard indicates this private header must not become a userspace contract.

## Test/Build Signals

- Build signal: all UVC implementation files include this header, so prototype mismatches and structure field changes surface as compile failures across `uvc_status.c`, `uvc_v4l2.c`, `uvc_video.c`, queue/control/driver files, and metadata code.
- Configuration signal: media-controller and input-related fields must compile correctly under different Kconfig combinations.
- Runtime signal: debug categories and quirk flags should produce expected behavior when module parameters enable logging or device IDs set quirks.
- Integration signal: V4L2 registration, streaming, status interrupts, and control ioctls all depend on the same `struct uvc_device` and `struct uvc_streaming` state remaining coherent.
