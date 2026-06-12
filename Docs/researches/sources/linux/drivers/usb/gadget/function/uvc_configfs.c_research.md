# Research: sources/linux/drivers/usb/gadget/function/uvc_configfs.c

## Purpose
This file implements configfs support for the USB Video Class gadget function. It creates the `control` and `streaming` directory hierarchy under a UVC function instance, exposes descriptor fields as configfs attributes, and converts user-created symlinks into the descriptor arrays consumed by the UVC function at bind time.

## Important APIs and Data Structures
The public entry point is `uvcg_attach_configfs()`. Internal building blocks include `struct uvcg_config_group_type`, `struct uvcg_control_header`, `struct uvcg_streaming_header`, `struct uvcg_format`, `struct uvcg_frame`, `struct uvcg_color_matching`, and `struct uvcg_extension`. Attribute helper macros such as `UVC_ATTR`, `UVC_ATTR_RO`, `UVCG_FRAME_ATTR`, and the format-specific macros generate most show/store handlers. Link operations on control class groups, streaming class groups, formats, extension units, and the top-level UVC function are the main state-changing APIs.

## Control Flow
`uvcg_attach_configfs()` initializes the function instance config group and recursively creates default children from `uvc_func_type`. The control branch creates header, processing, terminal, class, and extension-unit groups. The streaming branch creates header, uncompressed, MJPEG, framebased, color-matching, and class groups. Users create format and frame items, write descriptor attributes, and then create configfs symlinks: headers link to formats, class groups link to headers, formats can link to color-matching descriptors, and string items can link to UVC string fields. Streaming class links run `__uvcg_iter_strm_cls()` twice: once to count descriptor memory and once to fill a NULL-terminated descriptor pointer array.

## Dependencies
The file depends on configfs core APIs, Linux USB descriptor definitions, UVC descriptor constants, `f_uvc_opts` from `u_uvc.h`, gadget string configfs objects, `uvc_format_by_guid()`, dynamic allocation helpers, sorting, and the composite gadget function lifetime model.

## Integration Points
Descriptor arrays written into `f_uvc_opts` are consumed by the UVC function bind path outside this file. `uvc_v4l2.c` later walks `uvc->header->formats`, which originates from the linked streaming header built here. The top-level string links set `iad_index`, `vs0_index`, and `vs1_index`; extension-unit links set per-unit string descriptor indices. Speed-specific class directories (`fs`, `hs`, `ss`) populate `uvc_fs_control_cls`, `uvc_ss_control_cls`, `uvc_fs_streaming_cls`, `uvc_hs_streaming_cls`, and `uvc_ss_streaming_cls`.

## Risks
Many store paths reject changes when `opts->refcnt` or link counts are nonzero, so userspace must configure before binding the function. Hierarchy navigation relies on fixed configfs parent relationships and is protected with the subsystem mutex; incorrect tree shape returns `-EINVAL`. Descriptor array allocation and manual pointer arithmetic in streaming class linking are sensitive to size/count mismatches. Refcounts on color-matching descriptors and link counters on headers/formats must remain balanced to avoid stale descriptor references or unmodifiable objects.

## Test and Build Signals
Build coverage requires `USB_F_UVC`, configfs, and UVC descriptor headers. Runtime signals include successful creation of the default configfs tree, rejection of invalid links, `-EBUSY` when mutating linked or bound descriptors, correct format/frame enumeration through V4L2 after linking, and valid descriptor arrays for full-, high-, and superspeed class symlinks.
