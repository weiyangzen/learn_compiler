# Research: sources/linux/drivers/media/usb/pwc/pwc-uncompress.c

## Purpose
This file converts captured PWC frame payloads into either raw PWC frame output or planar YUV420 user buffers.

## Important APIs/data structures
The exported function is `pwc_decompress(struct pwc_device *pdev, struct pwc_frame_buf *fbuf)`. It uses vb2 plane access, `struct pwc_raw_frame`, device fields such as `pixfmt`, `frame_header_size`, `frame_size`, `vbandlength`, and codec-family macros.

## Control flow
The function obtains the destination vb2 plane and skips any PWC frame header in the captured data. For non-YUV420 pixel formats, it writes a raw-frame header with device type, band length, command bytes, and raw payload. For YUV420 with `vbandlength == 0`, it byte-shuffles native uncompressed data into Y, U, and V planes. For compressed YUV420, codec1 returns `-ENXIO`, while codec2/3 dispatches to `pwc_dec23_decompress()`.

## Dependencies
The file depends on `pwc.h`, `pwc-dec1.h`, `pwc-dec23.h`, vb2 buffer helpers, endian helpers, and PWC pixel format definitions.

## Integration points
`pwc-if.c` calls this through `buffer_finish()` when a DONE buffer is dequeued. `pwc-ctrl.c` sets the format, command buffer, frame sizes, and band length that determine which path runs.

## Risks
Codec1 compressed YUV is explicitly unsupported despite codec1 mode initialization. The uncompressed YUV shuffle assumes exact source layout and frame dimensions. Raw output payload sizing depends on `struct_size(raw_frame, rawframe, pdev->frame_size)`.

## Test/build signals
Runtime signals include correct vb2 payload sizes for raw and YUV420 formats, valid planar YUV for uncompressed and codec2/3 compressed modes, and expected `-ENXIO` behavior for codec1 compressed YUV requests.
