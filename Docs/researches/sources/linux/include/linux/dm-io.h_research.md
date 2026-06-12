# Research: sources/linux/include/linux/dm-io.h

## Purpose
This header declares the device-mapper asynchronous/synchronous I/O helper used to issue block I/O to one or more regions with flexible memory backing.

## Important APIs/Data Structures
`struct dm_io_region` identifies a block device, sector, and count. `struct page_list` chains pages. `enum dm_io_mem_type` selects page list, bio vector, vmalloc memory, or kmem memory. `struct dm_io_memory` describes the source or sink. `struct dm_io_notify` carries an optional completion callback, and `struct dm_io_request` combines operation attributes, memory, notify, and client.

## Control Flow
Callers create a `dm_io_client`, build a `dm_io_request`, and call `dm_io()` with one or more regions. If a notify callback is provided, completion is asynchronous and reports an error bitset; otherwise the caller waits for completion.

## Dependencies
It depends on block devices, bios, pages, block operation attributes, and device-mapper memory/client management.

## Integration Points
DM targets use this interface for metadata I/O, copying, zeroing, and multi-region writes without hand-building bios for every memory type.

## Risks
The memory type must match the provided pointer fields. Error reporting is region-indexed through an unsigned long bitset, so callers must handle partial failure across regions.

## Test/Build Signals
Signals include synchronous and asynchronous I/O tests, multiple region writes, each memory type, error-bit propagation, and client create/destroy leak checks.
