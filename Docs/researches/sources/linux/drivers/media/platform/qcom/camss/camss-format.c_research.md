# Research: sources/linux/drivers/media/platform/qcom/camss/camss-format.c

## Purpose
This file implements small shared CAMSS format lookup helpers. It maps V4L2 media-bus codes and memory pixel formats to entries in `struct camss_format_info`, and it supplies fallback behavior for callers that negotiate pad formats or video-node formats.

## Important APIs/Data Structures
The exported helpers are `camss_format_get_bpp()`, `camss_format_find_code()`, and `camss_format_find_format()`. They operate on arrays of `struct camss_format_info` from `camss-format.h`, which records media-bus code, bus bits per pixel, V4L2 pixel format, plane count, per-plane subsampling, and per-plane stored bits per pixel.

## Control Flow
`camss_format_get_bpp()` linearly scans a format table for a matching media-bus code and returns `mbus_bpp`; unknown codes trigger `WARN(1, "Unknown format\n")` and fall back to the first table entry. `camss_format_find_code()` either enumerates by index when `req_code` is zero or searches for an explicitly requested media-bus code; unsupported requests fall back to `code[0]`, while out-of-range enumeration returns `0`. `camss_format_find_format()` first requires both media-bus code and pixel format to match, then falls back to code-only matching, and finally returns `-EINVAL`.

## Dependencies
The file depends on Linux `WARN()` and errno definitions plus the data contract in `camss-format.h`. It does not access hardware and has no V4L2 object lifetime responsibilities.

## Integration Points
CAMSS subdevice and video-node code can share these helpers to keep format selection consistent across CSID, VFE, and capture paths. The code is table-driven, so SoC-specific format tables can be owned elsewhere while this file supplies common search semantics.

## Risks
Fallback-to-first-entry behavior is convenient for negotiation but can hide malformed format tables or unexpected media-bus codes. Callers must guarantee non-empty arrays because the fallback reads `formats[0]` or `code[0]`. The helpers are linear scans, which is acceptable for small static format tables but assumes table sizes remain modest.

## Test/Build Signals
Build coverage should catch prototype drift against `camss-format.h`. Runtime signals include absence of `WARN("Unknown format")`, successful media-bus code enumeration, and expected `-EINVAL` returns when a combined code/pixelformat pair is unsupported.
