# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-v4l2.c

## Purpose
This file exposes pvrusb2 hardware through Video4Linux2 character devices. It translates V4L2 file operations and ioctls into pvrusb2 channel, hardware-control, stream, and ioread operations, and registers video/radio nodes for each pvrusb2 context.

## Important APIs/data structures
Key local structures are `struct pvr2_v4l2`, `struct pvr2_v4l2_dev`, and `struct pvr2_v4l2_fh`. `struct pvr2_v4l2` owns the top-level channel and node pointers, `struct pvr2_v4l2_dev` embeds `struct video_device`, and `struct pvr2_v4l2_fh` stores per-open channel state, input maps, wait queues, and an optional `struct pvr2_ioread`. The exported API is `pvr2_v4l2_create(struct pvr2_context *)`.

## Control flow
`pvr2_v4l2_create()` allocates a V4L2 wrapper, initializes a pvr2 channel, creates/registers the video node, and conditionally creates/registers a radio node. Open allocates a file handle, constrains allowed inputs by node type, builds an ordinal-to-input map, and registers a `v4l2_fh`. Read/poll lazily call `pvr2_v4l2_iosetup()`, which claims the stream, creates an MPEG ioread object, installs a stream callback, selects stream type, and starts hardware streaming. Release tears down ioread state, callbacks, file-handle state, and possibly destroys the V4L2 wrapper after disconnect.

## Dependencies
The implementation depends on V4L2 core APIs (`video_device`, `v4l2_fh`, `video_ioctl2`, `v4l2_ioctl_ops`) and pvrusb2 internals (`pvr2_context`, `pvr2_channel`, `pvr2_hdw`, `pvr2_ctrl`, `pvr2_ioread`). Module parameters `video_nr`, `radio_nr`, and `vbi_nr` use `PVR_NUM` from `pvrusb2.h`.

## Integration points
`pvr2_ioctl_ops` maps V4L2 ioctls to pvrusb2 controls for standards, inputs, audio, tuner status, frequency, MPEG format, cropping/selection, and extended controls. `vdev_fops` provides open, release, read, poll, and ioctl entry points. Registration stores minor numbers through `pvr2_hdw_v4l_store_minor_number()` and links the hardware's V4L2 device through `pvr2_hdw_set_v4l2_dev()`.

## Risks
Lifetime handling is subtle because V4L2 core owns embedded `video_device` references while pvrusb2 owns the wrapper and channels. Disconnect logic must avoid parent-device references after unplug and wait for all open file handles to close before final destruction. Streaming is claimed lazily on read/poll, so errors can surface after open. The `pvr2_v4l2_internal_check()` path assumes `dev_video` exists when testing file-handle lists.

## Test/build signals
Build coverage should compile this file with media V4L2 headers and pvrusb2 internals. Runtime signals include successful `/dev/video*` and `/dev/radio*` registration, `VIDIOC_QUERYCAP`, input enumeration, MPEG format negotiation, read/poll streaming, stream on/off, and clean unregister after USB disconnect.
