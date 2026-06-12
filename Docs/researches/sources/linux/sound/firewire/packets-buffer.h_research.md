# Research: sources/linux/sound/firewire/packets-buffer.h

## Purpose
This header declares the shared isochronous packet-buffer helper used by FireWire audio code.

## Important APIs/Data Structures
It defines `struct iso_packets_buffer`, containing `struct fw_iso_buffer iso_buffer` and an array of per-packet `{ buffer, offset }` descriptors. It declares `iso_packets_buffer_init()` and `iso_packets_buffer_destroy()`.

## Control Flow
There is no executable control flow in this header. It establishes the contract that callers initialize a packet buffer with count, maximum packet size, and DMA direction, then destroy it when finished.

## Dependencies
The header includes Linux DMA mapping and FireWire headers. Implementations depend on the FireWire iso buffer API.

## Integration Points
It is included by FireWire audio protocol code that needs preallocated packet buffers and by `packets-buffer.c`, which provides the exported implementation.

## Risks
The structure exposes packet pointers and offsets directly, so callers must respect allocation lifetime and packet bounds. The API does not encode the packet count, so users must track that separately.

## Test/Build Signals
No direct tests exist. Build signals are successful compilation of users and exported symbol linkage. Runtime signals are correct DMA operation by drivers using this helper.
