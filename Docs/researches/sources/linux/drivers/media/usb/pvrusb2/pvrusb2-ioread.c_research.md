# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-ioread.c

## Purpose

`pvrusb2-ioread.c` implements a read-oriented adapter over `pvrusb2-io.c` streams. It allocates fixed storage for a 32-buffer stream, queues all idle buffers when enabled, exposes availability semantics, copies ready data to userspace, and optionally suppresses stream output until a configured sync key is found.

## Important APIs and Data Structures

`struct pvr2_ioread` stores the attached `pvr2_stream`, per-buffer storage pointers, optional sync key, sync search state, enable/spigot/stream-running flags, current buffer pointer, current data pointer/length/offset, and a mutex.

Constants set the buffer count to 32 and each buffer size to `PAGE_ALIGN(0x4000)`.

Public APIs include create/destroy, setup, stream retrieval, sync-key setup, enable/disable, availability probing, and userspace read.

## Control Flow

Creation allocates the wrapper and all 32 storage buffers. Setup tears down any old stream, kills it, sets its buffer count to zero, then assigns storage to each buffer in the new stream after setting the stream buffer count to 32.

Enabling queues every idle buffer and initializes sync state if a sync key exists. `pvr2_ioread_get_buffer` requeues the current buffer after consumption, then pulls the next ready buffer. Empty buffers with negative status stop the stream.

`pvr2_ioread_filter` searches for the sync key across buffer boundaries. Once found, the next read repeats the key into userspace before switching to normal buffer copying. `pvr2_ioread_avail` returns `-EIO` when disabled, `-EAGAIN` while waiting for sync or enough initial buffering, and zero when data can be read. `pvr2_ioread_read` copies bytes to userspace and returns copied length, `-EAGAIN`, or an error.

## Dependencies

The file depends on `pvrusb2-ioread.h`, `pvrusb2-debug.h`, kernel errno, string, MM/page alignment, allocation, mutex, and `copy_to_user` APIs.

## Integration Points

It consumes the stream API from `pvrusb2-io.c` and is intended for upper file-operation layers that expose pvrusb2 video data to userspace. The attached stream typically comes from `pvr2_hdw_get_video_stream` in the hardware layer.

## Risks

The sync search advances buffer offsets while looking for the key, so all data before sync is intentionally discarded. A userspace copy failure can lose data because the read loop may already have advanced through buffers or the sync-key replay state.

The implementation checks `cp->enabled` before locking in some paths and then locks for detailed operations, so correctness depends on normal single-reader usage. `pvr2_ioread_avail` uses buffering thresholds that can delay initial delivery until half the buffers are ready.

## Test and Build Signals

Build signals include compatibility with user-copy and stream APIs. Runtime tests should cover setup/teardown, enable/disable, zero-length reads, invalid userspace buffers, `-EAGAIN` before enough data is ready, stream error propagation, and sync-key matching when the key spans two stream buffers.
