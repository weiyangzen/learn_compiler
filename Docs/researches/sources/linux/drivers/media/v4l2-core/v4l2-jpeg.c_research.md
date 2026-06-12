# Research: sources/linux/drivers/media/v4l2-core/v4l2-jpeg.c

## Purpose
This file implements V4L2 helper data and parsing routines for JPEG headers. It supplies reference JPEG quantization and Huffman tables, zigzag ordering, and `v4l2_jpeg_parse_header()`, which validates and extracts marker-segment metadata from a JPEG byte stream for V4L2 codec drivers.

## Important APIs/Data Structures
The exported constants are `v4l2_jpeg_ref_table_luma_qt`, `v4l2_jpeg_ref_table_chroma_qt`, `v4l2_jpeg_zigzag_scan_index`, and the four reference Huffman tables. They are sized by declarations from `<media/v4l2-jpeg.h>`. The local `struct jpeg_stream` tracks `curr` and `end` pointers for bounded parsing. The public parser fills `struct v4l2_jpeg_header`, including `sof`, `sos`, DHT/DQT references, `frame`, optional `scan`, optional parsed Huffman/quantization table arrays, `restart_interval`, `app14_tf`, and `ecs_offset`.

## Control Flow
`v4l2_jpeg_parse_header()` initializes the stream, requires the first word to be SOI, then loops through markers using `jpeg_next_marker()`. SOF0/SOF1 are accepted and parsed by `jpeg_parse_frame_header()`, which validates precision, image dimensions, component count, sampling factors, and quantization selectors. DHT and DQT segments are recorded and either skipped or parsed into caller-provided table references. DRI updates the restart interval. APP14 is inspected for Adobe transform metadata. SOS records the scan header, optionally parses component selectors and entropy table selectors, sets `ecs_offset`, and stops before entropy-coded data. Progressive, lossless, differential, arithmetic, and TEM markers fail with `-EINVAL`.

## Dependencies
The implementation depends on kernel unaligned big-endian helpers, errno values, module/export macros, and V4L2 JPEG structures from `<media/v4l2-jpeg.h>`. It assumes marker constants and structure sizes consistent with ITU-T.81-style JPEG syntax.

## Integration Points
Codec drivers can link against the exported reference tables and parser to validate user buffers or derive hardware programming data from JPEG headers. `EXPORT_SYMBOL_GPL()` makes the helpers available to GPL kernel modules. The parser integrates with V4L2 JPEG control structures rather than allocating memory or owning buffers.

## Risks
The parser is intentionally conservative: unsupported JPEG variants return `-EINVAL`, so drivers using it must not expect progressive, arithmetic, or lossless streams to pass. DHT/DQT segment counts are stored modulo four in the compact reference arrays while `num_dht` and `num_dqt` still count all occurrences, so consumers must understand that only four reference slots are retained. The DQT parser uses frame precision, so malformed ordering where DQT precedes SOF may limit validation of 12-bit tables. Bounds checks are pervasive, but all output pointers must be initialized as documented by the caller.

## Test/Build Signals
Build coverage comes from compiling the V4L2 core object that includes this file. Useful runtime tests include baseline and extended sequential JPEG streams, invalid dimensions, component counts above `V4L2_JPEG_MAX_COMPONENTS`, truncated segments, APP14 transform markers, and streams with optional table parsing disabled by NULL output pointers.
