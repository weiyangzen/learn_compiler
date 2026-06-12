# Research: sources/linux/drivers/md/dm-vdo/indexer/io-factory.c

## Purpose

This file implements low-level block-device access helpers for the UDS index. It wraps a backing `block_device` in a reference-counted `io_factory`, creates `dm_bufio_client` instances for block ranges, and provides buffered reader/writer abstractions over contiguous index regions.

## Important APIs/Data Structures

`struct io_factory` stores the block device and refcount. `struct buffered_reader` tracks factory, bufio client, current buffer, range limit, block number, and read pointers. `struct buffered_writer` adds buffered write state and sticky error storage. Public functions create/replace/free factories, report writable size, create bufio clients, create/free readers/writers, read/verify buffered data, write buffered data or zeros, and flush writers.

## Control Flow

Readers create a bufio client at an offset, prefetch up to four blocks, and read sequentially by positioning buffers as needed. `uds_verify_buffered_data` consumes bytes only on match and restores the reader position on mismatch. Writers allocate new dm-bufio blocks, append bytes or zero fill, mark full buffers dirty, and flush/release on explicit flush or free. Factory references are held by readers/writers until destruction.

## Dependencies

It depends on Linux block device and dm-bufio APIs, atomics, VDO allocation/logging, numeric helpers, and constants from `io-factory.h`.

## Integration Points

`index-layout.c`, `index-page-map.c`, `open-chapter.c`, and `volume-index.c` serialize through buffered readers/writers. `volume` users obtain dm-bufio clients through layout and this factory. Session resume can replace the underlying block device through layout.

## Risks

The writer records a sticky error and returns it on later writes; callers must check every write/flush. `uds_free_buffered_writer` flushes and logs sync errors but cannot return them. Reader verification computes `reader->end - reader->start`, so it assumes the reader has been positioned. Bounds depend on `block_count` and can return `UDS_OUT_OF_RANGE` for oversized serialized data.

## Test/Build Signals

Tests should cover cross-block reads/writes, zero fills, verify success/failure with position restoration, out-of-range handling, factory replacement, and writer free after pending dirty buffer. Build signals include dm-bufio API compatibility and sector offset calculations.
