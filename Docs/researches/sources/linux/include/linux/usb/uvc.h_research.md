# Research: sources/linux/include/linux/usb/uvc.h

## Purpose
Provides kernel UVC GUID definitions for entity types, extension units, and video formats, plus a format lookup interface. It maps USB Video Class GUIDs to kernel-recognized format descriptors.

## Important APIs/Data Structures
Exports many 16-byte GUID macros for camera, output, processing, selector, ChromeOS and Microsoft extension units, pixel formats such as MJPEG/YUY2/NV12/Bayer/H264/H265/Z16, `uvc_format_desc`, and `uvc_format_by_guid`.

## Control Flow
UVC parsing code reads descriptors from a camera, compares GUIDs against the constants, and resolves known video formats through `uvc_format_by_guid`. Extension-unit controls use the GUID and control ID constants to identify vendor-specific operations.

## Dependencies
This header is mostly self-contained and uses fixed-width byte arrays. It relies on UVC driver code and V4L2 format handling to interpret descriptors and expose devices.

## Integration Points
Integrated by the USB video driver and V4L2 pipeline when enumerating camera controls, formats, and metadata capabilities. Extension GUIDs connect vendor-specific controls to driver policy.

## Risks
GUID byte order must match USB descriptors exactly. Adding formats without matching V4L2 mappings can expose unusable modes. Extension-unit controls are vendor-specific and need capability checks before use.

## Test/Build Signals
Build signals are UVC driver compilation. Runtime validation includes camera enumeration, format listing, GUID-to-format matching, extension control discovery, and streaming tests for compressed, raw, Bayer, depth, and metadata formats.
