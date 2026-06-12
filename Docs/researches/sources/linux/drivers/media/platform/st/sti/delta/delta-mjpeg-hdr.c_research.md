# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-mjpeg-hdr.c

## Purpose
This file parses enough MJPEG/JPEG header data to derive stream dimensions, precision, and component sampling before firmware decode.

## Important APIs/data structures
The exported API is `delta_mjpeg_read_header`. Internal helpers include `header_str` for diagnostics and `delta_mjpeg_read_sof` for Start Of Frame parsing. It fills `struct mjpeg_header` and its `mjpeg_component` array from marker payloads.

## Control flow
The parser scans the access-unit byte stream for JPEG markers, validates Start Of Image/marker structure, skips marker segments until it finds supported SOF markers, then reads precision, height, width, component count, sampling factors, and quantization table indices. It returns the data offset for the caller and logs parsed header information.

## Dependencies
The file depends on `delta.h` for device/context logging and `delta-mjpeg.h` for header structures and exported prototype.

## Integration points
`delta-mjpeg-dec.c` calls this parser before opening stream information and issuing decode commands. Parsed width/height become DELTA streaminfo and later frameinfo defaults.

## Risks
Malformed marker lengths, unsupported SOF variants, excessive component counts, or truncated input must be rejected without reading past the access-unit buffer. The parser intentionally covers only the header information needed by the backend, not a full JPEG validation pass.

## Test/build signals
Build signal is inclusion when MJPEG support is enabled. Runtime signals include successful header extraction from valid MJPEG frames, `-ENODATA`/errors for incomplete or unsupported headers, and correct streaminfo dimensions reported through V4L2.
