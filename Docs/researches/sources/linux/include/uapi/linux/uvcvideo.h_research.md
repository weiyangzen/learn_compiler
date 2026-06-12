# Research: sources/linux/include/uapi/linux/uvcvideo.h

## Purpose
`uvcvideo.h` exposes userspace ABI pieces for USB Video Class devices, especially driver-specific dynamic controls, extension-unit control access, UVC region-of-interest controls, and metadata-buffer records.

## Important APIs/Data Structures
The header defines UVC control data type constants such as `UVC_CTRL_DATA_TYPE_RAW`, `SIGNED`, `UNSIGNED`, `BOOLEAN`, `ENUM`, `BITMASK`, and `RECT`. Control capability bits include `UVC_CTRL_FLAG_SET_CUR`, `GET_CUR`, range-query flags, `RESTORE`, `AUTO_UPDATE`, and `ASYNCHRONOUS`. `struct uvc_menu_info` stores menu values and fixed-size names. `struct uvc_xu_control_mapping` maps an extension-unit selector into a V4L2 control ID and type, with a userspace pointer to menu information. `struct uvc_xu_control_query` carries raw unit, selector, query, size, and userspace data pointer. `struct uvc_meta_buf` records driver timestamp, USB SOF, payload header length, flags, and variable header bytes.

## Control Flow
Userspace first maps controls with `UVCIOC_CTRL_MAP`, then issues raw extension-unit requests through `UVCIOC_CTRL_QUERY`. Metadata delivery is buffer-based: a metadata node fills buffers with one or more `uvc_meta_buf` records, each followed by `length` bytes of payload header data.

## Dependencies
The file includes `<linux/ioctl.h>` for ioctl encoding and `<linux/types.h>` for UAPI integer and pointer annotations. It references `V4L2_CID_USER_UVC_BASE`, so it depends semantically on the V4L2 controls namespace.

## Integration Points
It integrates with the UVC driver, V4L2 control handling, USB Video Class request codes, and metadata capture nodes. Region-of-interest controls are allocated in the UVC-specific V4L2 user-control range.

## Risks
Risks center on pointer ABI and packed metadata parsing. `__user` pointers in ioctl structures require correct userspace/kernel copying, and `uvc_meta_buf` uses a flexible trailing byte array whose record size depends on `length`. Control IDs must remain inside the reserved UVC range to avoid collisions.

## Test/Build Signals
Signals include userspace compilation with the header, ioctl number stability checks for `UVCIOC_CTRL_MAP` and `UVCIOC_CTRL_QUERY`, V4L2 control enumeration tests on UVC devices, and metadata capture tests that validate timestamp, SOF, and payload header lengths.
