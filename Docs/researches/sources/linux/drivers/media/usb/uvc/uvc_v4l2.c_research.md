# Research: sources/linux/drivers/media/usb/uvc/uvc_v4l2.c

## Purpose

This file is the V4L2 userspace API layer for UVC streaming devices. It translates V4L2 file operations and ioctls into UVC format negotiation, frame interval selection, input selection, UVC extension-unit control access, and videobuf2 queue operations.

## Important APIs/Data Structures

- `uvc_pm_get()` and `uvc_pm_put()` wrap USB runtime PM with status endpoint reference management.
- `uvc_ioctl_ops` maps V4L2 ioctls to UVC handlers for formats, stream parameters, inputs, controls, frame sizes, frame intervals, events, and default UVC ioctls.
- `uvc_fops` exposes `.open`, `.release`, `.unlocked_ioctl`, optional `.compat_ioctl32`, `.mmap`, and `.poll`.
- `struct uvc_fh` is allocated per open file and links a V4L2 file handle to `struct uvc_video_chain` and `struct uvc_streaming`.
- `uvc_v4l2_try_format()` is the central format negotiation helper, producing a `struct uvc_streaming_control` probe and selected `struct uvc_format`/`struct uvc_frame`.
- UVC extension-unit support is handled through `uvc_ioctl_xu_ctrl_map()`, `uvc_control_add_xu_mapping()`, `UVCIOC_CTRL_MAP`, and `UVCIOC_CTRL_QUERY`, with compat versions for 32-bit userspace.

## Control Flow

- Opening a video node allocates `struct uvc_fh`, initializes a `v4l2_fh`, and records the stream and chain from `video_drvdata(file)`. Release cleans per-file control state and delegates queue teardown to `vb2_fop_release()`.
- Format setting calls `uvc_v4l2_try_format()`, which validates buffer type, chooses the requested or default FourCC, finds the closest frame size, chooses a frame interval, fills a probe control, calls `uvc_probe_video()`, and then updates the V4L2 format with negotiated device values.
- `VIDIOC_S_FMT` refuses changes once the vb2 queue is busy, then stores the negotiated control, current format, and current frame. `VIDIOC_TRY_FMT` performs the same probe without committing stream state.
- Stream-parameter handling converts between V4L2 fractions and UVC 100 ns frame intervals with `v4l2_fraction_to_interval()` and `v4l2_simplify_fraction()`, then probes the device for the closest supported interval.
- Input enumeration and get/set walk the chain selector and input terminal topology, using `UVC_SU_INPUT_SELECT_CONTROL` when a selector unit is active.
- V4L2 extended control ioctls check accessibility, begin a control transaction, get or stage individual controls, and either commit or roll back through the UVC control subsystem.
- `uvc_v4l2_unlocked_ioctl()` powers the camera only for ioctls that need live device access and lets passive ioctls run without runtime PM.

## Dependencies

- V4L2 ioctl, file-handle, control, and event frameworks from `<media/v4l2-*.h>`.
- videobuf2 helper ioctls and fops for buffer allocation, queueing, mmap, poll, stream-on, and stream-off.
- UVC video negotiation via `uvc_probe_video()` and selector/control transport via `uvc_query_ctrl()`.
- UVC control mapping/query helpers from the UVC control subsystem, including `uvc_ctrl_add_mapping()`, `uvc_ctrl_begin()`, `uvc_ctrl_get()`, `uvc_ctrl_set()`, `uvc_ctrl_commit()`, `uvc_ctrl_rollback()`, and `uvc_xu_ctrl_query()`.
- USB runtime PM and status endpoint helpers through `usb_autopm_get_interface()`, `usb_autopm_put_interface()`, `uvc_status_get()`, and `uvc_status_put()`.

## Integration Points

- Video device registration in the UVC driver uses `uvc_fops` and `uvc_ioctl_ops` to expose each stream as a V4L2 device node.
- vb2 queue ownership is shared with `uvc_queue` and `uvc_video`; this file decides when stream configuration can change, while streaming transfer start/stop is handled by vb2 callbacks elsewhere.
- `uvc_v4l2_try_format()` integrates UVC descriptor-derived formats with live device probe negotiation, so V4L2-visible formats reflect both static descriptors and device firmware behavior.
- Extension-unit ioctls provide the userspace escape hatch for vendor-specific controls, but final validation and storage are delegated to the UVC control layer.
- Event subscription attaches V4L2 control-event consumers to `uvc_ctrl_sub_ev_ops`.

## Risks

- Format probing issues USB control transfers from ioctl context. Broken firmware can return inconsistent format or frame indexes, so the helper intentionally falls back to defaults.
- `VIDIOC_S_FMT` and input selection must respect `vb2_is_busy()` or `uvc_queue_streaming()` to avoid changing active transfer parameters under queued buffers.
- Extension-unit menu mapping copies user-supplied arrays and names. The code caps menu counts, but any future field additions need the same overflow and lifetime care.
- Runtime PM coverage is per ioctl. Adding an ioctl to the wrong side of `uvc_v4l2_unlocked_ioctl()` can either access a suspended device or keep devices awake unnecessarily.
- Compat ioctl structures duplicate pointer-bearing UAPI layouts; changes to `struct uvc_xu_control_mapping` or `struct uvc_xu_control_query` need matching 32-bit translation updates.

## Test/Build Signals

- Build signal: `uvc_ioctl_ops` and `uvc_fops` must match current V4L2 operation signatures, and the compat path must compile only under `CONFIG_COMPAT`.
- Runtime signal: `v4l2-ctl --querycap`, format enumeration, frame-size/frame-interval enumeration, `VIDIOC_TRY_FMT`, and `VIDIOC_S_FMT` exercise the main negotiation path.
- Control signal: `VIDIOC_G_EXT_CTRLS`, `VIDIOC_S_EXT_CTRLS`, `VIDIOC_QUERY_EXT_CTRL`, `UVCIOC_CTRL_MAP`, and `UVCIOC_CTRL_QUERY` cover UVC control integration.
- PM signal: ioctls that touch hardware should balance `uvc_pm_get()` and `uvc_pm_put()` and keep the status endpoint active only during the transaction.
