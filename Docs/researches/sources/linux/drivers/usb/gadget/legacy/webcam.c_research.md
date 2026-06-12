# Research: sources/linux/drivers/usb/gadget/legacy/webcam.c

## Purpose

`webcam.c` is the legacy UVC webcam gadget wrapper. It supplies fixed UVC control and streaming descriptors for YUY2 and MJPEG formats at 360p and 720p, then delegates runtime video behavior to the `uvc` function.

## Important APIs and Data Structures

Important objects include `webcam_device_descriptor`, UVC control descriptors, streaming input header, YUY2/MJPEG format descriptors, frame descriptors, `uvcg_*` configfs-style structures, speed-specific descriptor arrays, and `webcam_config_driver`. Module parameters set `streaming_interval`, `streaming_maxpacket`, and `streaming_maxburst`. Function handles are `fi_uvc` and `f_uvc`.

## Control Flow

`webcam_bind()` obtains a UVC function instance, fills `struct f_uvc_opts` with streaming parameters and descriptor arrays, builds linked lists of frames and formats, assigns the streaming header, allocates string IDs, and registers the video configuration. `webcam_config_bind()` obtains the function and adds it. `webcam_unbind()` releases function and instance references.

## Dependencies

The file depends on USB composite core, UVC descriptor definitions from `linux/usb/video.h`, `u_uvc.h`, and `uvc_configfs.h`.

## Integration Points

It integrates with the UVC function by pre-populating the same option structures normally filled through configfs. Hosts interact with the UVC function for probe/commit controls, video node operation, and streaming endpoint transfers.

## Risks

Descriptor consistency is the main risk: frame sizes, intervals, bitrates, format counts, and header lists must match. Streaming packet and burst parameters are module-controlled and can exceed what some UDCs support. The static list entries are initialized at bind time, so repeated bind/unbind assumptions matter.

## Test and Build Signals

Build with UVC function support. Runtime tests should enumerate as `g_webcam`, inspect UVC descriptors with both full/high/super-speed hosts, open the V4L2 gadget-side interface, stream YUY2 and MJPEG at both resolutions, vary packet parameters, and unload after streaming.
