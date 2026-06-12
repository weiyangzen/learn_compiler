# Research: sources/linux/drivers/usb/gadget/function/uvc_video.h

## Purpose
This header declares the UVC gadget video-stream lifecycle API.

## Important APIs and Data Structures
It forward-declares `struct uvc_video` and declares `uvcg_video_enable()`, `uvcg_video_disable()`, and `uvcg_video_init()`.

## Control Flow
The header itself has no runtime control flow. Callers initialize a `struct uvc_video`, enable it when userspace starts streaming, and disable it on streamoff, disconnect, release, or event unsubscribe.

## Dependencies
It depends on callers already knowing the complete definitions of `struct uvc_video` and `struct uvc_device` from UVC internal headers.

## Integration Points
`uvc_v4l2.c` uses the enable/disable API for V4L2 stream control. UVC function setup code calls the init API during device setup. The implementation in `uvc_video.c` integrates these declarations with queue and USB request management.

## Risks
The narrow API hides complex ownership rules in the implementation; callers must not enable before endpoint setup or continue using the stream after disable. The implementation returns `-ENODEV` when the endpoint is not initialized.

## Test and Build Signals
Build success confirms declaration/definition consistency. Runtime signals include successful video initialization during gadget setup and clean stream transitions through V4L2 `STREAMON` and `STREAMOFF`.
