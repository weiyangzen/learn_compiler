# Research: sources/linux/include/uapi/linux/usb/g_uvc.h

## Purpose
This header defines the userspace event and response ABI for the USB Video Class gadget function.

## Important APIs/Data Structures
Event constants span connect, disconnect, stream on/off, setup, and data events. `struct uvc_request_data` carries control response length and data bytes. `struct uvc_event` carries either a USB control request or request data. `UVCIOC_SEND_RESPONSE` submits a control response.

## Control Flow
Userspace subscribes to or reads UVC gadget events, handles setup/data events from the host, and responds to control requests with `UVCIOC_SEND_RESPONSE`. Stream events coordinate video buffer production with host streaming state.

## Dependencies
It includes V4L2 event and USB control request types through related UAPI headers in the include environment.

## Integration Points
It integrates UVC gadget userspace daemons, V4L2 event handling, and USB control request processing.

## Risks
Control timing and response lengths are important for host compatibility. Event constants are tied to V4L2 private event ranges.

## Test/Build Signals
Build signals include compiling a UVC gadget application. Runtime signals include connect/setup/data events, accepted control responses, and stream on/off transitions during host use.
