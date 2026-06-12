# Research: sources/linux/drivers/media/v4l2-core/v4l2-ioctl.c

## Purpose
This file is the generic V4L2 ioctl dispatcher for video-device file operations. It centralizes userspace copy-in/copy-out, compat command translation, per-command argument cleanup, debug printing, priority checks, queue locking, format validation, control-handler delegation, and dispatch to driver-provided `struct v4l2_ioctl_ops` callbacks.

## Important APIs/data structures
- `video_ioctl2()` is the exported default ioctl entry point and calls `video_usercopy()` with `__video_do_ioctl()`.
- `video_usercopy()` translates compat/time32 commands, copies ioctl arguments from userspace into stack or heap buffers, handles nested userspace arrays, invokes the kernel ioctl function, and copies results back.
- `__video_do_ioctl()` validates the command against `vfd->valid_ioctls`, selects locking, checks priority, dispatches to the command wrapper or default driver ioctl, and emits debug output.
- `struct v4l2_ioctl_info` and the `v4l2_ioctls[]` table map ioctl numbers to wrapper functions, debug printers, and flags such as `INFO_FL_PRIO`, `INFO_FL_CTRL`, `INFO_FL_QUEUE`, `INFO_FL_ALWAYS_COPY`, and `INFO_FL_CLEAR`.
- Helper families implement standards (`v4l2_norm_to_name()`, `v4l2_video_std_frame_period()`, `v4l2_video_std_construct()`, `v4l_video_std_enumstd()`), format descriptions, format sanitization, buffer/streaming wrappers, tuner/frequency wrappers, control wrappers, crop/selection compatibility, event wrappers, debug-register wrappers, and DV-timing wrappers.
- `v4l2_translate_cmd()` handles compat and 32-bit time ioctl variants.

## Control flow
The ioctl path starts in `video_ioctl2()`. `video_usercopy()` translates the original command, allocates a temporary kernel argument buffer if needed, copies in only the input portion described by ioctl direction and `INFO_FL_CLEAR`, zeroes fields that should not be trusted from userspace, detects nested arrays for multi-planar buffers, EDID, extended controls, and subdev routing, copies those arrays into kernel memory, then calls `__video_do_ioctl()`.

`__video_do_ioctl()` optionally locks the media request queue for streamon/streamoff/reqbufs, selects a queue or device mutex based on the ioctl metadata and mem2mem/queue state, rejects unregistered devices, validates the ioctl bit, checks file-handle priority for mutating commands, and calls the table wrapper. Wrappers normalize and validate arguments before invoking driver callbacks: for example `check_fmt()` ensures buffer type matches device type and capabilities, `v4l_sanitize_format()` clears extended pixel fields and invalid colorimetry, and control wrappers prefer per-file-handle or device control handlers before driver callbacks.

After dispatch, `video_usercopy()` maps `-ENOIOCTLCMD` to `-ENOTTY`, traces QBUF/DQBUF, handles ioctls that must copy results back even on error, restores nested array pointers to userspace addresses, copies nested arrays and top-level results back, and frees temporary buffers.

## Dependencies
This file depends on core V4L2 device, file-handle, control, event, media-controller, mem2mem, videobuf2, compat, and trace-event headers. It also depends on driver-populated `struct video_device` fields such as `ioctl_ops`, `valid_ioctls`, `device_caps`, `queue`, `lock`, `v4l2_dev`, `prio`, and debug flags.

## Integration points
Most V4L2 drivers use `video_ioctl2` as their `.unlocked_ioctl` implementation. The dispatcher is the boundary between userspace ABI structures and driver callbacks. It integrates with `v4l2-fh.c` for priorities and per-handle controls, `v4l2-event.c` for event ioctls, `v4l2-ctrls` for control handler operations, VB2 for buffer operation semantics, and media requests through request queue locking.

## Risks
This file has a large ABI surface and many legacy compatibility paths. Risks include incomplete clearing of userspace-provided padding, incorrect nested-array size validation, wrong lock selection around queue ioctls, inconsistent priority checks, and wrapper behavior that subtly differs from direct driver callbacks. Format sanitization and selection/crop compatibility protect drivers but can mask caller mistakes. The source snapshot contains visible text anomalies, including a duplicated comment opener in `v4l_fill_fmtdesc()` and an apparent truncated/garbled region in the captured output around standard enumeration/debug-chip handling; a real build should be used to distinguish display truncation from source corruption.

## Test/build signals
Build coverage should include compat, non-compat, 32-bit time translation, media-controller requests, mem2mem queues, and debug-register configuration. Functional tests should exercise each ioctl class: querycap, enum/get/set/try format, buffers and streaming, controls through file-handle and device handlers, event subscription/dequeue, tuner/frequency, crop/selection compatibility, EDID, DV timings, routing nested arrays, and copy-back-on-error cases.
