# Research: sources/linux/include/media/v4l2-jpeg.h

## Purpose
`v4l2-jpeg.h` declares helpers and data structures for parsing JPEG headers and accessing standard JPEG quantization/Huffman reference tables. It is intended for V4L2 JPEG codec drivers that need metadata from compressed JPEG buffers.

## Important APIs/Data Structures
Constants define component/table limits, Huffman table selectors, reference Huffman table lengths, and 8x8 block size. `struct v4l2_jpeg_reference` points into a JPEG buffer segment/table. Frame and scan structures model JPEG frame component specs, frame header, scan component specs, and scan header. `enum v4l2_jpeg_app14_tf` represents APP14 transform flags. `struct v4l2_jpeg_header` stores segment references, parsed frame/scan data, optional quantization and Huffman table arrays, restart interval, entropy-coded segment offset, and APP14 transform flag.

The parser API is `v4l2_jpeg_parse_header()`. Extern arrays expose zigzag indices and default luma/chroma quantization and Huffman tables.

## Control Flow
Callers initialize optional pointers in `struct v4l2_jpeg_header` to NULL or valid memory, then call `v4l2_jpeg_parse_header()` with a buffer and length. The parser fills segment references and parsed header fields, including frame dimensions, component layout, subsampling, table references, restart interval, and entropy-coded-segment offset.

## Dependencies
The header includes `linux/v4l2-controls.h` for JPEG chroma subsampling and related V4L2 control definitions.

## Integration Points
It integrates with JPEG encoder/decoder drivers, V4L2 codec controls, and compressed-buffer validation. The parsed output can be used to configure hardware blocks, select tables, determine subsampling, and locate entropy-coded payload.

## Risks
Segment references point into the original buffer, so the buffer must remain valid while references are used. Optional scan/table pointers must be initialized correctly before parsing. The parser handles header metadata, not full JPEG decode validation. Hardware may support fewer components, tables, or transform variants than the parser can describe.

## Test/Build Signals
Tests should parse baseline JPEGs with luma/chroma tables, missing optional tables, restart intervals, APP14 transform flags, different chroma subsampling layouts, truncated headers, malformed segment lengths, and buffers with up to the defined maximum components and tables.
