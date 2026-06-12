# Research: sources/linux/drivers/usb/mon/mon_text.c

## Purpose
This file implements the debugfs text usbmon interfaces. It converts URB submit, completion, and error events into bounded human-readable records for per-bus and all-bus monitor files.

## Important APIs and Data Structures
`struct mon_event_text` stores one captured event, including URB identity, timestamp, bus/device/endpoint, transfer type, status, setup bytes, short data sample, and up to five ISO descriptors. `struct mon_reader_text` owns a per-open event slab, event list, wait queue, formatting buffer, and embedded `struct mon_reader`.

## Control Flow
Opening a text file allocates a reader, slab cache, print buffer, and registers callbacks with `mon_reader_add()`. Submit/complete/error callbacks capture event metadata while the bus lock is held, bound queue depth by `EVENT_MAX`, and wake readers. Read waits for an event unless nonblocking, formats either legacy `t` or bus-qualified `u` output, copies buffered text to userspace, and frees the event. Release unregisters the reader and drains queued events.

## Dependencies
The file depends on debugfs, USB URB and endpoint helpers, scatterlist access, slabs, wait queues, timekeeping, user-copy helpers, mutexes, and shared usbmon bus/reader structures.

## Integration Points
`mon_text_init()` creates `/sys/kernel/debug/usbmon`; `mon_text_add()` creates `Nt`, `Nu`, and `Ns` files for buses. `mon_main.c` calls reader callbacks during USB event dispatch. `mon_stat.c` supplies the `s` file operations.

## Risks
The text interface intentionally caps captured data at 32 bytes and ISO descriptors at five, so it is not a complete payload capture path. Queue overflow increments `cnt_text_lost`. Highmem or DMA-coalesced scatterlist data may be marked unavailable instead of copied.

## Test and Build Signals
Runtime signals include creation of debugfs files, blocking and nonblocking reads behaving correctly, formatted `S`, `C`, and `E` records during USB traffic, lost-event counters increasing under reader backpressure, and clean close without queued-event leaks.
