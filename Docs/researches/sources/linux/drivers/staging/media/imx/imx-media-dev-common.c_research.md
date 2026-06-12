# Research: sources/linux/drivers/staging/media/imx/imx-media-dev-common.c

## Purpose

`imx-media-dev-common.c` contains common media-controller setup for i.MX5/6/7 media devices. It finalizes async subdevice probing, creates missing CSI-2 links, builds per-pad lists of reachable video devices, handles link notifications, forwards subdevice events to video nodes, and initializes/registers the shared media and V4L2 device objects.

## Important APIs and Data Structures

The file operates mainly on `struct imx_media_dev`, `struct imx_media_video_dev`, and `struct imx_media_pad_vdev`. It exports `imx_media_probe_complete()`, `imx_media_dev_init()`, and `imx_media_dev_notifier_register()`.

Important internal routines are `imx_media_create_csi2_links()`, `imx_media_add_vdev_to_pad()`, `imx_media_create_pad_vdev_lists()`, `imx_media_inherit_controls()`, `imx_media_link_notify()`, and `imx_media_notify()`.

## Control Flow

`imx_media_dev_init()` allocates `imx_media_dev`, initializes the `media_device`, `v4l2_device`, notifier, mutex, bus information, notify callback, and master video-device list. `imx_media_dev_notifier_register()` rejects an empty notifier and registers it with either caller-supplied operations or the default complete handler.

On async completion, `imx_media_probe_complete()` locks the media device, creates CSI-2 fwnode links to CSI or CSI mux subdevices, builds pad-to-video-device reachability lists, registers subdevice devnodes, unlocks, and registers the media device. The reachability lists start from each registered video device's source link and recursively walk upstream through sink pads.

Link notifications first defer to `v4l2_pipeline_link_notify()`. Before disabling a link, controls on reachable video devices are reset; after enabling a link, controls are inherited from the newly reachable upstream subdevices. `imx_media_notify()` forwards `V4L2_DEVICE_NOTIFY_EVENT` from a subdevice to all video devices reachable from that subdevice's pads.

## Dependencies

This file depends on V4L2 controls/events/ioctls, media controller link notification, V4L2 async notifiers, and local structures from `imx-media.h`.

## Integration Points

Top-level probe code in `imx-media-dev.c` calls `imx_media_dev_init()` and `imx_media_dev_notifier_register()`. Capture devices added by `imx_media_add_video_device()` are later indexed by this file for control inheritance and event forwarding. CSI-2 links created here complement links created by subdevice async notifiers.

## Risks

Pad reachability assumes each video entity has a first link that points back to the source pad; unusual link order or missing links can break control/event propagation. Control reset on pre-disable frees and reinitializes handlers on video devices, so callers must not keep stale control references. The file locks `imxmd->mutex` while traversing media topology and defers media graph locking to V4L2 helpers, so lock ordering should be preserved.

The inspected file contains a duplicated `if (!(spad->flags & MEDIA_PAD_FL_SINK))` line in `imx_media_inherit_controls()`. It appears harmless if compiled exactly as a duplicate condition, but it is a source-quality and review signal.

## Test and Build Signals

Build signals should include no warnings around duplicated condition blocks and successful exports. Runtime signals include media device registration after async completion, `/dev/v4l-subdev*` creation, automatic CSI-2 links, control visibility changes when links are enabled or disabled, and FIM event propagation from subdevices to subscribed video nodes.
