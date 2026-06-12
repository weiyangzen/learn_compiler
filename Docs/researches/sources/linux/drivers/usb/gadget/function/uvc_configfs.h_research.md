# Research: sources/linux/drivers/usb/gadget/function/uvc_configfs.h

## Purpose
This header defines the configfs-facing data model for the UVC gadget function. It gives `uvc_configfs.c` and adjacent UVC code a shared representation of control headers, streaming headers, formats, frames, color matching descriptors, and extension units.

## Important APIs and Data Structures
The exported API is `uvcg_attach_configfs(struct f_uvc_opts *opts)`. Important structures are `struct uvcg_control_header`, `struct uvcg_color_matching`, `struct uvcg_format`, `struct uvcg_format_ptr`, `struct uvcg_streaming_header`, `struct uvcg_frame`, `struct uvcg_frame_ptr`, `struct uvcg_uncompressed`, `struct uvcg_mjpeg`, `struct uvcg_framebased`, and `struct uvcg_extension`. The enum `uvcg_format_type` distinguishes uncompressed, MJPEG, and framebased formats. Inline helpers convert from `config_item` or `config_group` to owning UVC configfs objects.

## Control Flow
The header does not execute control flow directly. It shapes how configfs callbacks allocate objects, link formats into headers, link frames into formats, and expose those relationships to runtime code. The `uvcg_streaming_header` format list and each `uvcg_format` frame list are the key traversal paths for descriptor generation and V4L2 enumeration.

## Dependencies
It depends on `<linux/configfs.h>`, `u_uvc.h`, UVC descriptor definitions included transitively, and kernel container/list conventions. The flexible descriptor declaration uses `DECLARE_UVC_HEADER_DESCRIPTOR(1)`.

## Integration Points
`uvc_configfs.c` owns allocation and mutation of these structures. `uvc_v4l2.c` reads `uvcg_format`, `uvcg_frame`, and GUID fields to translate configured UVC formats into V4L2 pixel formats. The UVC function option object `f_uvc_opts` embeds the configfs group used by `to_f_uvc_opts()`.

## Risks
The conversion helpers assume valid configfs object types; using them on the wrong node would produce invalid container pointers. Some structures contain dynamic arrays (`dw_frame_interval`, `baSourceID`, `bmControls`) whose lifetime is managed in `uvc_configfs.c`, so callers must not cache freed pointers. The `uvcg_frame` packed anonymous descriptor layout must stay consistent with descriptor-copy logic.

## Test and Build Signals
Build signals are compile-time consistency between this header, `uvc_configfs.c`, `uvc_v4l2.c`, and the UVC descriptor definitions. Runtime validation comes from configfs object creation, frame/format enumeration, and successful UVC gadget binding with generated descriptor arrays.
