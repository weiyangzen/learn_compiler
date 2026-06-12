# Research: sources/linux/include/media/jpeg.h

## Purpose
Defines JPEG marker byte constants used by media JPEG parser/encoder/decoder code.

## Important APIs/Data Structures
- JPEG_MARKER_* constants cover TEM, SOF0, DHT, RST base, SOI, EOI, SOS, DQT, DRI, DHP, APP0, and COM markers.

## Control Flow
Parser code compares marker bytes from JPEG streams against these constants to identify segment boundaries and metadata/payload sections.

## Dependencies
- No direct includes.

## Integration Points
- Used by V4L2 codec drivers or helpers that need common JPEG marker names.

## Risks
- RST is a range base (0xd0) rather than a single marker family member; consumers must handle RST0..RST7 correctly.
- The header does not define segment length parsing or entropy-coded state handling.

## Test/Build Signals
Compile JPEG users and parse streams containing SOI/SOS/EOI, quant/huffman tables, restart markers, and APP/COM segments.
