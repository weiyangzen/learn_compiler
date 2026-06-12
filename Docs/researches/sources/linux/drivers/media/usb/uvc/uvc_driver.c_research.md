# Research: sources/linux/drivers/media/usb/uvc/uvc_driver.c

## Purpose
This file is the main USB Video Class driver core. It binds UVC USB interfaces, parses VideoControl and VideoStreaming descriptors, builds entity graphs and video chains, registers V4L2/media/video/metadata devices, manages probe/disconnect and power transitions, declares module parameters, and carries the USB device ID/quirk table.

## Important APIs/data structures
Key globals include module parameters `uvc_clock_param`, `uvc_hw_timestamps_param`, `uvc_no_drop_param`, `uvc_dbg_param`, and `uvc_timeout_param`. Important helper types come from `uvcvideo.h`: `struct uvc_device`, `struct uvc_streaming`, `struct uvc_format`, `struct uvc_frame`, `struct uvc_entity`, and `struct uvc_video_chain`. Major entry points include `uvc_find_endpoint()`, `uvc_entity_by_id()`, `uvc_register_video_device()`, USB callbacks `uvc_probe()`, `uvc_disconnect()`, `uvc_suspend()`, `uvc_resume()`, `uvc_reset_resume()`, and module init/exit.

## Control flow
Probe allocates and initializes a `uvc_device`, applies device-info quirks from the ID table or module parameter, parses VideoControl descriptors, optionally parses a privacy GPIO entity, scans valid video chains, initializes controls and metadata formats, registers media/V4L2 devices, registers video and metadata nodes for streams, initializes status handling, and enables autosuspend where allowed. Descriptor parsing starts at `uvc_parse_control()`: headers lead to `uvc_parse_streaming()` for each streaming interface, while input/output terminals, selector units, processing units, extension units, and vendor-specific units are allocated as entities. `uvc_scan_device()` walks output terminals backward and forward to build chains, using a fallback heuristic for known broken topologies. Registration creates vb2 queues and video devices through `uvc_register_video_device()`. Disconnect unregisters video/status/media resources and drops references; final release in `uvc_delete()` frees controls, entities, streams, and USB references.

## Dependencies
The file depends on Linux USB core, USB Video Class descriptors, GPIO descriptors and IRQs for privacy controls, V4L2/media-controller APIs, videobuf2 integration through other UVC files, module parameters, and shared UVC helpers from `uvcvideo.h`. It calls into `uvc_ctrl.c`, `uvc_queue.c`, `uvc_metadata.c`, `uvc_debugfs.c`, status/video/V4L2 code outside this work item, and `uvc_entity.c` under media-controller builds.

## Integration points
The USB device ID table includes generic UVC matches plus device-specific quirks and metadata formats, including iSight, RealSense, Logitech, Syntek, and other hardware workarounds. `uvc_register_video_device()` is reused by normal video and metadata registration. Media-controller registration is conditional on `CONFIG_MEDIA_CONTROLLER`. Status endpoint handling feeds control events, while suspend/resume coordinates streaming stop/start and control restoration.

## Risks
Descriptor parsing is exposed to malformed device firmware and must preserve length checks, ID collision handling, and quirk behavior. Entity-chain construction has many topology corner cases; fallback scanning assumes a single-chain device. Probe unwind spans USB interface claims, V4L2/media registration, controls, status URBs, debugfs, GPIO IRQs, and stream objects. The large quirk table is behavioral ABI for many devices. Power-management resume must handle both normal and reset resume while not restarting disconnected streams.

## Test/build signals
Build signals include successful `uvcvideo` linking with all objects in the Makefile and no media-controller guard mismatches. Runtime signals include binding generic and quirked UVC devices, parsed formats/frames visible via V4L2 ioctls, registered video and metadata nodes, functional controls, status events, privacy GPIO events when present, clean suspend/resume/reset-resume, and clean disconnect with no leaked claimed interfaces.
