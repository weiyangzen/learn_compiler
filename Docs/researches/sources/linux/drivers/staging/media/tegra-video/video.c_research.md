# Research: sources/linux/drivers/staging/media/tegra-video/video.c

## Purpose
Implements the aggregate Host1x Tegra video driver that owns the top-level media device and V4L2 device, registers child platform drivers, initializes host1x subdevices, forwards V4L2 events, and coordinates cleanup.

## Important APIs/Data Structures
`host1x_video_driver` is the Host1x aggregate driver. `drivers[]` registers `tegra_csi_driver`, `tegra_vip_driver`, and `tegra_vi_driver`. `tegra_v4l2_dev_release()` owns final media/V4L2 cleanup, and `tegra_v4l2_dev_notify()` queues subdevice events to channel video nodes.

## Control Flow
Module init registers the host1x aggregate driver and then platform drivers. Probe allocates `tegra_video_device`, initializes/registers media and V4L2 devices, calls `host1x_device_init()` to initialize child clients, and, in TPG mode, creates internal V4L2 nodes/links. Remove cleans TPG links if needed, exits host1x children, and drops the V4L2 device reference so release can clean channels and media objects.

## Dependencies
Depends on host1x, platform driver registration, media device, V4L2 device/event APIs, vb2 queue state, and the platform drivers declared in `video.h`.

## Integration Points
This file is the entry point that binds VI, CSI, and VIP pieces into one media graph. It gives common `vi.c` and `csi.c` access to shared `tegra_video_device` through host1x driver data.

## Risks
Registration order matters: the host1x aggregate and child platform drivers must both be present. Event forwarding assumes subdev hostdata points to a valid VI channel. Cleanup is reference-counted through V4L2 release, so premature channel freeing would break open video nodes.

## Test/Build Signals
Logs include failed media device registration, V4L2 registration failure, TPG graph setup failure, and successful module registration as `tegra-video`. Source-change events during streaming trigger `vb2_queue_error()`.
