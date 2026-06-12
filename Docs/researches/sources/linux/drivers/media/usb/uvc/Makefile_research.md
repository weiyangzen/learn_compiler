# Research: sources/linux/drivers/media/usb/uvc/Makefile

## Purpose
This Makefile describes how the UVC driver object is assembled from its source files and when it is linked into the kernel build.

## Important APIs/data structures
`uvcvideo-objs` lists the objects that form `uvcvideo.o`: driver core, queue handling, V4L2 operations, video streaming, controls, status handling, iSight support, debugfs support, and metadata support. `uvc_entity.o` is appended only when `CONFIG_MEDIA_CONTROLLER=y`. `obj-$(CONFIG_USB_VIDEO_CLASS)` controls whether `uvcvideo.o` is built.

## Control flow
There is no runtime control flow. During kbuild evaluation, the base object list is created, media-controller entity support is conditionally added, and the final module/built-in object is selected according to `CONFIG_USB_VIDEO_CLASS`.

## Dependencies
This file depends on kbuild conventions and configuration symbols defined by the UVC Kconfig and the broader media subsystem. The object list assumes corresponding C files in the same directory.

## Integration points
It links the source files covered here with other UVC files outside this work item, such as `uvc_v4l2.c`, `uvc_video.c`, and `uvc_status.c`. The conditional `uvc_entity.o` integration matches `#ifdef CONFIG_MEDIA_CONTROLLER` paths in `uvc_driver.c`.

## Risks
Omitting an object from `uvcvideo-objs` would cause unresolved symbols or missing runtime features. Building `uvc_entity.o` only for built-in media-controller support means media graph code must remain guarded consistently.

## Test/build signals
Build signals include `uvcvideo.o` being produced when `CONFIG_USB_VIDEO_CLASS` is set and absence of unresolved references for queue, control, metadata, debugfs, status, and media-controller functions.
