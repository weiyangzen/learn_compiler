# Research: sources/linux/drivers/media/common/uvc.c

## Purpose
`uvc.c` provides common USB Video Class format mapping code. It maps UVC 16-byte format GUIDs to V4L2 fourcc pixel formats and exports a lookup helper for UVC-related drivers.

## Important APIs/Data Structures
The core data structure is the static `uvc_fmts[]` table of `struct uvc_format_desc`, with each row pairing a `UVC_GUID_FORMAT_*` GUID with a `V4L2_PIX_FMT_*` fourcc. The exported API is `uvc_format_by_guid(const u8 guid[16])`, which returns a matching descriptor or `NULL`.

## Control Flow
`uvc_format_by_guid()` iterates over the fixed table, compares the supplied GUID with each descriptor using `memcmp(..., 16)`, and returns the first match. Unknown GUIDs fall through to `NULL`.

## Dependencies
The file depends on Linux kernel, module, string, types, USB UVC format GUID definitions, and V4L2 pixel-format definitions. It exports the lookup with `EXPORT_SYMBOL_GPL()`.

## Integration Points
USB video drivers can use this common helper while parsing UVC descriptors to translate firmware/device GUIDs into V4L2 formats exposed to userspace. It centralizes mappings for common raw, compressed, Bayer, depth, infrared, and vendor-like formats.

## Risks
The first match wins, so aliases that intentionally map to the same V4L2 format are fine, but duplicate GUIDs with different fourccs would be ambiguous. Devices advertising unsupported proprietary GUIDs receive `NULL` and need driver-specific fallback handling. Adding new mappings requires keeping GUID definitions and V4L2 fourcc support synchronized.

## Test/Build Signals
Build signals include successful compilation against current `linux/usb/uvc.h` and `linux/videodev2.h` definitions. Runtime/unit signals include known GUIDs returning expected fourccs, unknown GUIDs returning `NULL`, and UVC descriptor parsing exposing the intended V4L2 formats.
