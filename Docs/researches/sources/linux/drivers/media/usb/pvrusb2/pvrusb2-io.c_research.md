# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-io.c

## Purpose

`pvrusb2-io.c` implements the pvrusb2 USB bulk streaming buffer engine. It manages a pool of URB-backed buffers, moves them among idle, queued, and ready lists, submits receive URBs to a configured USB endpoint, tolerates a configurable number of transient transfer failures, and reports stream statistics.

## Important APIs and Data Structures

`struct pvr2_stream` owns three buffer lists, list counts, byte counts, the buffer pointer array, target and actual pool size, callback data, USB device and endpoint, locks, failure tolerance, and processed byte/failure counters.

`struct pvr2_buffer` owns one transfer buffer, its state, storage pointer and size, used byte count, transfer status, owning stream, list node, and URB.

Public functions implement the API declared in `pvrusb2-io.h`: stream create/destroy/setup, callback registration, stats, buffer count management, idle/ready/named buffer lookup, stream kill, buffer storage assignment, queueing, and buffer result accessors.

## Control Flow

Stream setup flushes existing transfers, installs the USB device and endpoint, and records the failure tolerance. `pvr2_stream_set_buffer_count` grows or shrinks the buffer pool toward the target; new buffers start idle and own allocated URBs.

`pvr2_buffer_queue` kills any current URB for the buffer, moves it to queued state, fills a bulk receive URB with the configured endpoint and storage pointer, and submits it. `buffer_complete` records byte counts or tolerated failures, moves the buffer to ready, and invokes the stream callback when configured.

`pvr2_stream_kill` cancels queued URBs, returns queued and ready buffers to idle, and then tries to satisfy the target buffer count. Destroy flushes and shrinks the pool to zero.

## Dependencies

The file depends on Linux USB URB APIs, list handling, spinlocks, mutexes, allocation helpers, errno values, and pvrusb2 debug tracing. It is protocol-neutral except for using USB bulk receive pipes.

## Integration Points

`pvrusb2-hdw.c` creates and configures the hardware video stream against the pvrusb2 video endpoint. `pvrusb2-ioread.c` assigns fixed storage to each stream buffer, queues idle buffers, consumes ready buffers, and requeues them after readout.

## Risks

`pvr2_buffer_queue` ignores the return value from `usb_submit_urb`, leaving the buffer marked queued even if submission fails. Most later errors are caught by completion status, but immediate submission failure can be hard to diagnose.

The ready/idle accessors do not acquire the stream lock, so they rely on external usage patterns and can race if multiple consumers manipulate one stream. Buffer shrinking only removes idle buffers from the end of the array; non-idle buffers can delay target reduction.

## Test and Build Signals

Build signals include compatibility with current USB URB and allocation APIs. Runtime signals include correct idle/queued/ready counts, callback delivery, increasing `bytes_processed`, expected `buffers_failed` behavior under injected errors, and clean cancellation on stream stop, disconnect, and destroy.
