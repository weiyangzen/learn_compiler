# Research: sources/linux/drivers/media/v4l2-core/v4l2-fh.c

## Purpose
This file provides standard V4L2 file-handle lifecycle helpers. It allocates or initializes `struct v4l2_fh`, attaches it to a `struct file`, joins/leaves the owning `video_device` file-handle list, manages per-handle priority state, and cleans up event subscriptions and media-source state on release.

## Important APIs/data structures
- `v4l2_fh_init()` initializes a caller-supplied file handle and inherits the video-device control handler.
- `v4l2_fh_add()` stores the file handle in `filp->private_data`, opens priority state, and links the handle into `vdev->fh_list`.
- `v4l2_fh_open()` is a default open helper that allocates a handle with `kzalloc_obj()`, initializes it, and adds it to the file.
- `v4l2_fh_del()` removes the handle from the video-device list, closes priority state, and clears `private_data`.
- `v4l2_fh_exit()` disables the media source, unsubscribes all V4L2 events, destroys the subscription mutex, and marks the handle detached.
- `v4l2_fh_release()` is a default release helper for handles allocated by `v4l2_fh_open()`.
- `v4l2_fh_is_singular()` checks whether the owning video device has only this file handle open.

## Control flow
Initialization sets `fh->vdev`, inherits `vdev->ctrl_handler`, initializes list heads, marks the video device as using V4L2 file handles, enables priority ioctls in `vdev->valid_ioctls`, initializes priority as unset, prepares the event wait queue, event lists, event sequence counter, and subscription mutex.

Add/remove operations synchronize the `vdev->fh_list` with `vdev->fh_lock`. Add also calls `v4l2_prio_open()`, while delete calls `v4l2_prio_close()` after list removal. The release helper performs the full sequence: delete from the list, exit event/media state, then free the allocated handle.

## Dependencies
This file depends on V4L2 video-device state, V4L2 priority helpers, V4L2 event helpers, ioctl valid-bit tracking, and media-controller source management through `v4l_disable_media_source()`.

## Integration points
Drivers can use `v4l2_fh_open()` and `v4l2_fh_release()` as default file operations or embed `struct v4l2_fh` in a larger private state and call the lower-level init/add/del/exit helpers manually. `v4l2-event.c` assumes these helpers created the wait queue and event lists. `v4l2-ioctl.c` uses file handles for priority checks and per-handle control handlers.

## Risks
Drivers that embed `struct v4l2_fh` must call the lifecycle functions in the right order and must not free private state before event unsubscribe and media-source cleanup. `v4l2_fh_is_singular()` returns false for null/detached handles, so callers that use it for first/last-open behavior need to handle zero as either not singular or invalid. Setting valid priority ioctls during initialization means a device using file handles exposes priority operations even if the driver did not explicitly set them earlier.

## Test/build signals
Useful runtime tests include repeated open/release, embedded-handle open error cleanup, event subscription cleanup on release, priority changes across multiple opens, and singular-open behavior for first/last user. Build coverage follows normal V4L2 core dependencies and requires the file-handle helpers to remain consistent with event and ioctl code.
