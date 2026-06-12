# Research: sources/linux/drivers/gpu/drm/vboxvideo/hgsmi_defs.h

## Purpose
Defines the low-level HGSMI buffer header, tail, sequence flags, checksum field, and channel array size.

## Important APIs/Data Structures
- `struct hgsmi_buffer_header` stores data size, sequence flags, channel, channel info, and sequence metadata.
- `struct hgsmi_buffer_tail` stores reserved data and checksum.
- `HGSMI_BUFFER_HEADER_F_SEQ_*` values describe single and sequenced buffers.

## Control Flow
- `vbox_hgsmi.c` creates a single-buffer command by placing this header before payload data and the tail after it, then computing a checksum over offset/header/tail.

## Dependencies
- Depends on exact packed layout shared with the VirtualBox host.

## Integration Points
- Included by `vbox_hgsmi.c` and underpins every HGSMI command buffer.

## Risks
- Alignment, packing, checksum coverage, and size constants are protocol-critical.

## Test/Build Signals
- Runtime signal is successful host parsing of submitted command buffers.
