# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-ioread.h

## Purpose

`pvrusb2-ioread.h` declares a read-oriented wrapper around the lower-level pvrusb2 stream buffer API. It turns ready USB stream buffers into a stateful `read` interface suitable for V4L-style userspace reads.

## Important APIs and Data Structures

`struct pvr2_ioread` is opaque. The API includes create/destroy, setup against a `struct pvr2_stream`, stream retrieval, optional sync-key configuration, enable/disable, availability probing, and userspace read.

The sync-key API allows a caller to provide a byte pattern that must appear before the wrapper opens the data stream.

## Control Flow

Callers create an ioread object, attach it to a configured `pvr2_stream`, optionally set a sync key, enable it to queue stream buffers, poll availability with `pvr2_ioread_avail`, then call `pvr2_ioread_read` to copy data to userspace. Disabling stops the stream wrapper and kills queued stream buffers.

## Dependencies

This header depends on `pvrusb2-io.h` for the underlying stream type. The implementation depends on kernel memory allocation, mutexes, page alignment, userspace copy helpers, and pvrusb2 debug tracing.

## Integration Points

The wrapper is expected to be used by file-operation layers that need a blocking or pollable byte stream from `pvr2_hdw_get_video_stream`. It integrates directly with `pvrusb2-io.c` by setting stream buffer storage and requeueing consumed buffers.

## Risks

The read API depends on a live stream configured with valid USB endpoint state. Sync-key filtering can withhold data until the pattern is found and consumes data while searching. Userspace copy failures can lose data because the buffer offsets may already be advanced.

## Test and Build Signals

Build coverage should catch signature drift with `pvrusb2-io.h`. Runtime validation should check enable/disable cycles, `-EAGAIN` availability behavior, successful read counts, sync-key alignment across buffer boundaries, and clean error propagation when the underlying stream reports transfer failures.
