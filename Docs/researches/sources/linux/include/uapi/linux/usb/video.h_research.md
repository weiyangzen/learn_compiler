# Research: sources/linux/include/uapi/linux/usb/video.h

## Purpose
This header exports USB Video Class descriptor constants, control selectors, terminal types, streaming flags, color metadata enums, and descriptor layouts.

## Important APIs/Data Structures
Constants cover UVC subclasses, descriptor subtypes, endpoint subtypes, request codes, VideoControl and VideoStreaming controls, terminal types, status and payload flags, and control capabilities. Structures model descriptor headers, VC headers, input/output/camera terminals, selector/processing/extension units, control endpoints, streaming headers, color matching, streaming controls, and uncompressed/MJPEG/frame-based format and frame descriptors.

## Control Flow
UVC code parses descriptors during enumeration, maps units and controls from selector constants, negotiates streaming with probe/commit controls, and interprets payload header flags such as PTS, SCR, EOF, and FID during video transfer.

## Dependencies
It depends on Linux fixed-width/endian types and USB descriptor conventions.

## Integration Points
It integrates UVC host drivers, V4L2 camera support, and UVC gadget descriptor/control handling.

## Risks
Many descriptors are variable length and version-sensitive. Incorrect control selector mapping or probe/commit field handling can break host-camera negotiation.

## Test/Build Signals
Build signals include UVC parser/gadget compilation and descriptor size checks. Runtime signals include successful camera enumeration, control queries, stream negotiation, and valid video payload parsing.
