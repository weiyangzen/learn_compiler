# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-debug.c

## Purpose
This file provides string formatting and summary logging helpers for DELTA stream, frame, and decode-session diagnostics.

## Important APIs/data structures
The exported functions are `delta_streaminfo_str`, `delta_frameinfo_str`, and `delta_trace_summary`. They format `struct delta_streaminfo`, `struct delta_frameinfo`, and counters from `struct delta_ctx`.

## Control flow
The string helpers check for null input and then render format, dimensions, profile/level, DPB, field mode, crop, and pixel aspect information into caller-supplied buffers. `delta_trace_summary` exits if stream information is not valid, otherwise it logs stream details plus decoded/output/dropped/error counters.

## Dependencies
The file depends on `delta.h` for structures, flags, and V4L2 field/format values, and `delta-debug.h` for prototypes. It uses kernel `snprintf` and device debug logging.

## Integration points
The V4L2 core and codec backends can call these helpers when tracing format negotiation, header parsing, frameinfo derivation, and release summaries.

## Risks
Formatting buffers are caller-owned, so too-small buffers lose detail. FourCC values are printed by casting integer addresses to character pointers, which is a common kernel idiom but depends on endianness convention. The frameinfo helper tests streaminfo flag names for crop/pixel aspect, so naming consistency matters.

## Test/build signals
Build validates exported helper prototypes. Runtime signal is readable debug output after stream headers are parsed and at context summary points, with counters matching decode-session behavior.
