# Research: sources/linux/drivers/gpu/drm/udl/udl_transfer.c

## Purpose
Compresses framebuffer horizontal lines into DisplayLink 16-bit bulk transfer commands and manages URB rollover during rendering.

## Important APIs and Data Structures
Defines pixel conversion helpers, compression constants for raw/RLE/RLX command sizes, `udl_compress_hline16()`, and exported `udl_render_hline()`. It uses `struct urb`, `struct udl_device`, and protocol constants from `udl_proto.h`.

## Control Flow
Pixel helpers convert framebuffer pixels to big-endian 16-bit values. The compressor scans a line, chooses raw, run-length, or extended run-length commands based on repeated pixels and available space, and advances output pointers. `udl_render_hline()` writes line commands into the current URB, submits full URBs, obtains replacements, and returns the current URB for continued batching.

## Dependencies
Depends on Linux unaligned access helpers and local UDL URB/protocol declarations.

## Integration Points
Called by `udl_modeset.c` damage handling to upload changed scanlines. Uses `udl_submit_urb()`, `udl_get_urb()`, and `udl_urb_completion()` from `udl_main.c`.

## Risks
Compression boundary calculations must avoid URB buffer overruns. Unsupported pixel formats must be filtered before this path. Submission failure during rollover can drop updates.

## Test and Build Signals
Signals include correct rendering for varied damage widths, repeated and non-repeated pixel patterns, URB boundary stress tests, and absence of transfer-buffer overruns.
