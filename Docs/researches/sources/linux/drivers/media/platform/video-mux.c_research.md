# Research: sources/linux/drivers/media/platform/video-mux.c

## Purpose
This platform driver exposes a V4L2 media-controller subdevice for a video stream mux controlled by the Linux mux consumer API. It maps enabled media links on sink pads to the selected hardware mux input and forwards streaming to the active upstream subdevice.

## Important APIs/data structures
`struct video_mux` owns the `v4l2_subdev`, async notifier, pads, `mux_control`, mutex, and active sink index. Key callbacks are `video_mux_link_setup`, `video_mux_s_stream`, `video_mux_set_format`, `video_mux_init_state`, `video_mux_notify_bound`, `video_mux_probe`, and `video_mux_remove`. The default pad format is 1x1 `MEDIA_BUS_FMT_Y8_1X8`.

## Control flow
Probe initializes a subdevice, counts graph endpoints, treats the highest-numbered port as source, gets a mux control, creates sink/source pads, finalizes the subdev, registers async remote endpoints, and registers the subdev. Link setup selects exactly one active sink via `mux_control_try_select()` and mirrors that sink format to the source pad; disabling the active sink deselects the mux. Streaming checks that an active sink exists, finds the remote source pad, validates that it is a V4L2 subdevice, and calls upstream `video.s_stream`.

## Dependencies
The driver depends on platform OF graph data, `devm_mux_control_get`, V4L2 subdev state helpers, async notifier APIs, media entity links, and the mux framework. It accepts many media bus formats and normalizes unsupported codes to `MEDIA_BUS_FMT_Y8_1X8`.

## Integration points
It integrates between multiple upstream video subdevices and one downstream source pad in a media graph. `v4l2_create_fwnode_links()` wires bound upstream devices to the mux subdevice. Link validation is delegated to `v4l2_subdev_link_validate`.

## Risks
Only one sink link may be enabled; enabling a second while another is active returns `-EBUSY`. Streaming on an inactive mux returns `-EINVAL`. Format propagation is tied to the active sink, so userspace must enable links deliberately before relying on source pad format. Dangling endpoints are skipped for backward compatibility, which can hide incomplete device-tree wiring.

## Test/build signals
Build requires the media controller, V4L2 subdev, mux consumer, OF graph, and platform-driver infrastructure. Runtime signals include a `video-mux` compatible node probing, media links appearing, sink link enable selecting the expected mux state, and upstream `s_stream` being called only for the active input.
