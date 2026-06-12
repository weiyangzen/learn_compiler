# Research: sources/linux/include/media/v4l2-fh.h

## Purpose
`v4l2-fh.h` defines the mandatory V4L2 file-handle object used to store per-open state for V4L2 framework features. It ties an opened file to its `video_device`, optional control handler, priority, event subscription queues, and optional memory-to-memory context.

## Important APIs/Data Structures
`struct v4l2_fh` contains list linkage into `video_device.fh_list`, a `video_device` pointer, optional `v4l2_ctrl_handler`, local priority, wait queue for events, subscription mutex, lists of subscribed and available events, available count, event sequence, and a `v4l2_m2m_ctx` pointer.

Helpers include `file_to_v4l2_fh()`, `v4l2_fh_init()`, `v4l2_fh_add()`, `v4l2_fh_open()`, `v4l2_fh_del()`, `v4l2_fh_exit()`, `v4l2_fh_release()`, `v4l2_fh_is_singular()`, and `v4l2_fh_is_singular_file()`.

## Control Flow
Drivers using the framework initialize a file handle in their open callback, add it to the video device list, and store it in `file->private_data`. The convenience `v4l2_fh_open()` allocates, initializes, and adds a basic handle. On release, drivers delete the handle from the device list, exit framework resources such as events, and free it, or use `v4l2_fh_release()` for the common path.

## Dependencies
The header includes Linux file, kconfig, list, and videodev2 headers. It forward-declares `video_device` and `v4l2_ctrl_handler`, while `struct v4l2_m2m_ctx` is used as a pointer field.

## Integration Points
`v4l2-fh` is the link between file operations, event delivery, control handlers, priorities, and memory-to-memory instances. `v4l2-dev.h` marks devices using `V4L2_FL_USES_V4L2_FH`, `v4l2-event.h` stores subscriptions on `v4l2_fh`, and `v4l2-mem2mem.h` stores per-file M2M context through `m2m_ctx`.

## Risks
The header states file handles are mandatory for drivers. `v4l2_fh_add()` requires prior initialization and mutates `file->private_data`; `v4l2_fh_del()` resets it. Cleanup order matters: delete from the list and call exit before freeing. Singular-file checks return false for NULL private data, which can hide missing initialization if callers do not check open success.

## Test/Build Signals
Runtime signals include `file->private_data` pointing to the file handle after open, correct `fh_list` membership, clean event-resource release, accurate singular-handle detection, and successful operation of convenience open/release paths for simple drivers.
