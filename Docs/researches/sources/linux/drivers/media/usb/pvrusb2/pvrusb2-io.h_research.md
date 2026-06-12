# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-io.h

## Purpose

`pvrusb2-io.h` declares the pvrusb2 USB bulk streaming buffer API. It abstracts streams and buffers so the hardware layer can configure a USB endpoint and higher layers can queue, read, recycle, and monitor transfer buffers without seeing URB internals.

## Important APIs and Data Structures

`enum pvr2_buffer_state` describes buffer ownership: none, idle, queued, or ready. `pvr2_stream_callback` is invoked when data becomes available.

`struct pvr2_stream` and `struct pvr2_buffer` are opaque. `struct pvr2_stream_stats` reports counts for queued, idle, and ready buffers, plus processed/failed buffer totals and processed bytes.

The API covers stream creation/destruction, endpoint setup, callback registration, stats, target buffer count, idle/ready/named buffer lookup, ready count, stream kill, buffer storage assignment, buffer byte count/status/id lookup, and queueing.

## Control Flow

The normal flow is to create a stream, call `pvr2_stream_setup` with a USB device, endpoint, and failure tolerance, set a target buffer count, attach storage to idle buffers, queue them, receive ready callbacks, drain ready buffers, and requeue them. `pvr2_stream_kill` cancels queued transfers and recycles ready buffers.

## Dependencies

This header depends on Linux USB and list headers. The implementation adds spinlocks, mutexes, URBs, allocation helpers, and pvrusb2 debug tracing.

## Integration Points

`pvrusb2-hdw.c` creates and configures the video stream using endpoint `PVR2_VID_ENDPOINT`. `pvrusb2-ioread.c` builds a user-readable streaming adapter on top of this buffer API by assigning fixed storage to stream buffers and copying ready data to userspace.

## Risks

The API exposes buffers as opaque handles but leaves lifecycle sequencing to callers. `pvr2_buffer_set_buffer` only succeeds for idle buffers, so setup must occur before queueing. `pvr2_buffer_queue` depends on a configured USB device and endpoint. Ready and idle accessors return list heads without an explicit public lock, so callers must follow the intended single-owner stream consumption pattern.

## Test and Build Signals

Build signals include successful compilation against USB APIs. Runtime signals include stable buffer counts, callbacks when ready data first appears, no failed URBs beyond configured tolerance, and clean `pvr2_stream_kill` behavior during stream stop or disconnect.
