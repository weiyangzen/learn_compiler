# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-jpeg.h

## Purpose
This header provides static JPEG header data and quantization tables used by the SOLO6x10 encoder V4L2 path when exporting MJPEG frames. It supplies a baseline header template whose dimensions and DQT segment are patched per encoder channel and quality setting.

## Important APIs and Data Structures
`jpeg_header[]` is the default byte sequence for a JPEG frame header, including marker segments such as SOI, comment, DQT, Huffman tables, SOF0, and SOS.

`SOF0_START` marks the offset of the SOF0 segment so encoder code can patch image height and width. `DQT_START` and `DQT_LEN` mark the quantization segment replacement area.

`jpeg_dqt[4][DQT_LEN]` provides four quantization-table variants. `solo_update_mode()` selects one by calling `solo_g_jpeg_qp()` and copies it into the per-channel JPEG header.

## Control Flow
This header has no executable flow. At encoder allocation, `solo6x10-v4l2-enc.c` copies `jpeg_header` into `solo_enc->jpeg_header` and records `jpeg_len`. During mode updates, it patches SOF0 width/height bytes and replaces the DQT bytes. During buffer finish for MJPEG, the prepared header is copied into the front of the scatter-gather buffer.

## Dependencies
The header depends only on kernel integer types made available by includers. Its offsets are tightly coupled to the exact byte layout of `jpeg_header`.

## Integration Points
The sole listed integration is the encoder V4L2 implementation. MJPEG payload assembly expects hardware JPEG data to follow this software-supplied header and uses `DQT_START`, `DQT_LEN`, and `SOF0_START` as fixed offsets.

## Risks
Any edit to `jpeg_header[]` can invalidate the hard-coded offsets. There is no compile-time assertion that `SOF0_START + 8` or `DQT_START + DQT_LEN` remain inside the array. The quantization index must remain in the range 0-3; the caller currently obtains it from `solo_g_jpeg_qp()`.

## Test and Build Signals
Build success only checks syntax and availability of `u8`. Runtime validation is MJPEG-specific: encoded frames should include correct dimensions, decoders should accept the generated JPEG stream, and changing JPEG QP should alter the copied DQT segment.
