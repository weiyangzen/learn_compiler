# Research: sources/linux/sound/firewire/packets-buffer.c

## Purpose
This file implements a helper for allocating and indexing a DMA-capable FireWire isochronous buffer as a sequence of packet slots.

## Important APIs/Data Structures
Exports are `iso_packets_buffer_init()` and `iso_packets_buffer_destroy()`. The file initializes `struct iso_packets_buffer`, which contains a FireWire `fw_iso_buffer` plus an array of packet descriptors with CPU buffer pointers and DMA offsets.

## Control Flow
Initialization allocates the packet descriptor array, cache-aligns the packet size, computes packets per page and number of pages, initializes the FireWire iso buffer, then assigns each packet descriptor to an offset inside the allocated pages. Failure paths free intermediate allocations. Destroy releases the FireWire iso buffer and packet array.

## Dependencies
It depends on FireWire core `fw_iso_buffer_init()`/destroy, page addressing, DMA direction values, allocation helpers, and `kmalloc_objs()`.

## Integration Points
The helper is declared in `packets-buffer.h` for FireWire audio drivers that need many fixed-size packet buffers. It abstracts packet-slot indexing away from individual protocol drivers.

## Risks
If `packet_size` exceeds a page after cache alignment, initialization returns `-EINVAL`. Callers must destroy only initialized buffers and must use a packet size that covers their maximum payload. The helper does not zero packet memory.

## Test/Build Signals
No local tests exist. Build validation is symbol export resolution. Runtime validation is successful DMA buffer allocation and correct packet offsets under varying packet counts and sizes.
