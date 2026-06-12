# Research: sources/linux/include/linux/dm-bufio.h

## Purpose
This header declares the device-mapper buffered I/O cache used by DM targets that store metadata in block-sized units.

## Important APIs/Data Structures
`struct dm_bufio_client` and `struct dm_buffer` are opaque handles. `dm_bufio_client_create()` configures a block device, block size, reserved buffers, auxiliary data size, alloc callback, and flags such as `DM_BUFIO_CLIENT_NO_SLEEP`. APIs cover read/get/new, prefetch, release, dirty marking, synchronous and asynchronous writeback, flush, discard, forgetting cached blocks, and retrieving block/aux/client data.

## Control Flow
A DM target creates a client, reads or creates metadata blocks into `dm_buffer` handles, mutates data returned by `dm_bufio_get_block_data()`, marks buffers dirty, releases them, and later writes dirty buffers or destroys the client.

## Dependencies
The interface depends on block devices, sectors, GFP allocation flags, bio priority, and `dm-io` for underlying I/O client access.

## Integration Points
It is used by metadata-heavy device-mapper targets such as thin provisioning or cache-like targets. `dm_bufio_get_dm_io_client()` exposes the underlying I/O client for coordinated DM operations.

## Risks
Buffers must be released after use. Dirty marking must cover full or partial updates before release. No-sleep clients constrain allocation paths and can fail more often.

## Test/Build Signals
Signals include DM target builds, metadata read/write tests, dirty writeback and flush ordering, discard behavior, and memory pressure tests with reserved and no-sleep buffers.
