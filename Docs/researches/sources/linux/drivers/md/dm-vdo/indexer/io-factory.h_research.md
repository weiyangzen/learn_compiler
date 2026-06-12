# Research: sources/linux/drivers/md/dm-vdo/indexer/io-factory.h

## Purpose

This header declares the I/O factory and buffered sequential I/O interfaces used by the indexer. It centralizes the 4 KiB UDS block size and sector conversion constants.

## Important APIs/Data Structures

The header exposes opaque `struct io_factory`, `struct buffered_reader`, and `struct buffered_writer`. It declares `UDS_BLOCK_SIZE`, `SECTORS_PER_BLOCK`, factory lifecycle and replacement APIs, writable-size lookup, dm-bufio creation, buffered reader creation/free/read/verify, and buffered writer creation/free/write/flush.

## Control Flow

Callers create a factory from a block device, then make short-lived readers or writers for specific block offsets and counts. Readers consume serialized streams. Writers append serialized streams and flush complete block buffers. The factory is released after all dependent readers/writers and layout/volume users are done.

## Dependencies

It includes Linux `dm-bufio.h`, which also provides block-device related declarations used by the prototypes.

## Integration Points

`index-layout.h` exposes volume bufio creation using this layer. Layout, open chapter, page map, and volume index serializers all accept `buffered_reader` and `buffered_writer` pointers declared here.

## Risks

The opaque types hide lifetime rules; callers must still free readers/writers and not overrun declared block counts. The constant block size is embedded in the persistent layout assumptions, so changing it would be a format-level change.

## Test/Build Signals

Build signals include all serializer prototypes matching this header and `SECTOR_SHIFT` availability. Runtime coverage should include sequential I/O spanning multiple blocks and verifying behavior on undersized regions.
