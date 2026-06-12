# Research: sources/linux/drivers/misc/ibmasm/event.c

## Purpose
Maintains a circular buffer of service-processor events and supports blocking per-file event readers for ibmasmfs.

## Important APIs/Data Structures
Public functions are `ibmasm_receive_event()`, `ibmasm_get_next_event()`, `ibmasm_cancel_next_event()`, `ibmasm_event_reader_register()`, `ibmasm_event_reader_unregister()`, `ibmasm_event_buffer_init()`, and `ibmasm_event_buffer_exit()`. Main structures are `struct event_buffer`, `struct ibmasm_event`, and `struct event_reader`.

## Control Flow
Initialization allocates a buffer with ten event slots, serial numbers starting at one, and an empty reader list. Interrupt-time event receipt clamps size, copies MMIO data into the next slot under `sp->lock`, advances the circular index and serial, then wakes all readers. A reader waits until its `next_serial_number` is behind the writer or cancellation is requested, then copies the matching event into reader-local storage and advances its serial.

## Dependencies
Depends on `ibmasm.h`, `lowlevel.h`, spinlocks, wait queues, list handling, allocation, and MMIO copy helpers.

## Integration Points
`dot_command.c` dispatches `sp_event` messages here. `ibmasmfs.c` registers one `event_reader` per open event file and exposes blocking reads and cancellation writes to userspace.

## Risks
Readers that fall more than the circular buffer depth behind lose events by design. `wake_up_event_readers()` iterates the reader list without taking `sp->lock`, relying on surrounding usage to avoid concurrent unregister races. Event data is opaque and not validated.

## Test/Build Signals
Runtime validation includes event file reads blocking until service-processor events arrive, write cancellation waking readers, and serial-number advancement without crashes under multiple readers.
