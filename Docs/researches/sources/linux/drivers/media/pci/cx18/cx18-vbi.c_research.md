# Research: sources/linux/drivers/media/pci/cx18/cx18-vbi.c

## Purpose
Processes cx18 Vertical Blank Interval buffers after firmware DMA completion. It converts raw VIP raster data into user-facing raw VBI frames or decoded sliced VBI records, and can package sliced VBI into MPEG private stream data for insertion.

## Important APIs/Data Structures
Public API is `cx18_process_vbi_data`. Internal helpers include `copy_vbi_data`, `compress_raw_buf`, `compress_sliced_buf`, and `_cx18_process_vbi_data`. It uses `struct v4l2_sliced_vbi_data`, `struct v4l2_decode_vbi_line`, cx18 VBI state arrays, and per-buffer `bytesused`.

## Control Flow
For VBI stream MDLs, the file iterates buffers until an empty buffer. Each buffer is byte-swapped from firmware order. Raw VBI strips SAV codes, compresses the frame, appends a frame counter compatibility value, and increments frame state. Sliced VBI finds EAV markers, asks the AV subdevice to decode lines, copies decoded data into the buffer, optionally builds MPEG private stream payloads, and adjusts MDL `bytesused`.

## Dependencies
Depends on cx18 driver state, ioctl helpers such as `cx18_raw_vbi` and `cx18_service2vbi`, queue byte-swap helpers, V4L2 subdevice VBI decode operations, and VBI size constants.

## Integration Points
Called after MDLs complete and before VBI data is exposed to userspace or inserted into MPEG data. Stream startup in `cx18-streams.c` configures the raw/sliced VBI geometry this code assumes.

## Risks
`compress_raw_buf` notes that it ignores input size, so malformed or short DMA buffers are sensitive. The code assumes each buffer in the MDL is one complete VBI frame ending at the buffer boundary. Header endianness depends on the preceding 32-bit swap.

## Test/Build Signals
Build confirms V4L2 VBI interfaces. Runtime signs include correct raw VBI frame sizes, decoded sliced lines, MPEG VBI insertion sizes, and absence of buffer overrun or corrupted VBI output.
