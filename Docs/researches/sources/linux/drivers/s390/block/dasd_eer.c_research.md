# Research: sources/linux/drivers/s390/block/dasd_eer.c

## Purpose

`dasd_eer.c` implements the DASD extended error reporting character device. It lets user space open `/dev/dasd_eer` and read structured trigger records describing serious DASD/ECKD events such as fatal I/O errors, PPRC suspension, no path, no space, auto-quiesce, and state changes. Each open file gets an independent ring buffer so multiple readers can consume the same event stream independently.

The file also manages per-device SNSS requests used to collect state-change data for ECKD devices before emitting a state-change trigger.

## Important APIs and Data Structures

- Module parameter: `eer_pages` controls how many pages are allocated per open reader ring buffer.
- `struct eerbuffer` stores one reader's page array, total size, page count, head/tail offsets, residual bytes from a partially read record, and list membership.
- Global buffer state: `bufferlist`, `bufferlock`, and `dasd_eer_read_wait_queue` coordinate producer writes across all open readers and blocking reads.
- Ring-buffer helpers: `dasd_eer_get_free_bytes()`, `dasd_eer_get_filled_bytes()`, `dasd_eer_write_buffer()`, `dasd_eer_read_buffer()`, and `dasd_eer_start_record()` manage length-prefixed records and discard old records when space runs out.
- Allocation helpers: `dasd_eer_allocate_buffer_pages()` and `dasd_eer_free_buffer_pages()` own per-reader pages.
- `struct dasd_eer_header` is the user-visible record header: total size, trigger id, timestamp seconds/useconds, and bus ID.
- Trigger writers: `dasd_eer_write_standard_trigger()`, `dasd_eer_write_snss_trigger()`, and exported `dasd_eer_write()` build event records and wake readers.
- SNSS support: exported `dasd_eer_snss()`, callback `dasd_eer_snss_cb()`, exported `dasd_eer_enable()`, and exported `dasd_eer_disable()` allocate, queue, reuse, and free one SNSS `dasd_ccw_req` per EER-enabled ECKD device.
- Character-device operations: `dasd_eer_open()`, `dasd_eer_close()`, `dasd_eer_read()`, `dasd_eer_poll()`, `dasd_eer_fops`, `dasd_eer_init()`, and `dasd_eer_exit()` register and serve a misc device named `dasd_eer`.

## Control Flow

Initialization allocates a `miscdevice`, names it `dasd_eer`, assigns `dasd_eer_fops`, and registers it with a dynamic minor. Exit deregisters and frees that descriptor.

On open, the driver validates `eer_pages`, allocates an `eerbuffer`, allocates the configured number of zeroed pages, attaches the buffer to `filp->private_data`, and links it into the global `bufferlist` under `bufferlock`. On close, it unlinks the buffer under the same lock and frees all pages and metadata.

Producers call exported `dasd_eer_write()`. If the target device has no `device->eer_cqr`, the event is ignored. Standard triggers create a header, optionally walk the CQR recovery chain to append every valid 32-byte sense-data block, append an `"EOR"` marker, and write the record to every open buffer. State-change triggers are written after an SNSS request completes and append the 44-byte SNSS result when available.

SNSS state-change collection is serialized with `DASD_FLAG_EER_IN_USE`. If a second SNSS event arrives while the request is active, `DASD_FLAG_EER_SNSS` records that another pass is needed. The callback writes the state-change trigger, clears the in-use bit if the request is still current, and immediately restarts SNSS when a pending bit was set. If EER was disabled while the request was active, the callback frees the old request after dropping the device lock.

Reads are record-oriented but allow partial record delivery. `dasd_eer_read()` serializes user copies with `readbuffer_mutex` because `copy_to_user()` can sleep. Under `bufferlock`, it either continues a residual record, detects that a residual was overwritten, or blocks until a new length prefix is available. Data is copied into a single-page staging buffer while locked and then copied to user space after releasing the spinlock. Poll reports readable when the buffer head and tail differ.

## Dependencies

The file includes Linux misc-device, file, poll, mutex, waitqueue, allocation, user-copy, atomic, module, and module-parameter support. It includes S390 EBCDIC helpers and DASD internals through `dasd_int.h`, plus ECKD opcodes through `dasd_eckd.h`.

It depends on DASD core request allocation/freeing, request queue scheduling, device flags, `device->eer_cqr`, `dasd_get_sense()`, `dasd_schedule_device_bh()`, `dasd_smalloc_request()`, and `dasd_sfree_request()`. It requires the ECKD discipline name to be `"ECKD"` when enabling EER and builds an SNSS CCW with `DASD_ECKD_CCW_SNSS`.

## Integration Points

- Exported `dasd_eer_write()` is called by DASD error paths to publish triggers.
- Exported `dasd_eer_snss()` is called when state-change sense data must be collected asynchronously.
- Exported `dasd_eer_enable()` and `dasd_eer_disable()` are device-level controls for allocating/freeing the per-device SNSS request.
- The misc device is the user-space integration point. Consumers open/read/poll `dasd_eer` and receive length-prefixed records containing `dasd_eer_header`, optional sense/SNSS data, and an end marker.
- ECKD-specific integration is explicit: only devices whose discipline name is `"ECKD"` can enable EER, and SNSS uses ECKD command constants.

## Risks

- Ring-buffer overwrite semantics can invalidate a partially read record. The code marks this by setting `residual = -1`; user space then gets `-EIO`. Changes to record removal must preserve this behavior.
- Producers write to all open buffers under a spinlock. Adding sleeping operations or large work inside that lock would be unsafe.
- `readbuffer` is only one page. The implementation copies at most the caller-requested/effective count into that page, so callers requesting more than a page while a record is larger could overflow if effective count exceeds `PAGE_SIZE`. The current code relies on the read staging design and should be treated carefully if record sizes or read semantics change.
- SNSS enable/disable races are subtle because callbacks can run after disabling and after a new request has been installed. The code compares `device->eer_cqr` with the completed request before deciding whether to reuse or free it.
- The trigger payload is a binary ABI to user space. Reordering `dasd_eer_header` fields, changing the `"EOR"` marker size, or changing sense-data append rules would break consumers.

## Test and Build Signals

- Build signals: exported symbols should resolve for DASD core users, and misc-device registration should compile with kernel file-operation signatures.
- Runtime signals: `dasd_eer_init()` should create a dynamic misc device named `dasd_eer`; open should fail with `-EINVAL` for invalid `eer_pages`; poll should become readable after a trigger.
- Functional tests should cover multiple simultaneous readers, blocking and nonblocking reads, partial-record reads, buffer-overwrite invalidation, and close while events are being written.
- Device tests should cover enabling on ECKD devices, rejection on non-ECKD or offline devices, SNSS queuing/requeueing under repeated state-change triggers, and disable while an SNSS request is active.
