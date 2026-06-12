# Research: sources/linux/drivers/platform/chrome/wilco_ec/event.c

## Purpose
This optional driver forwards Wilco EC ACPI events to userspace through a character device. It receives ACPI Notify events, reads packed event data with the `QSET` ACPI method, queues parsed events, and lets one userspace client read or poll `/dev/wilco_eventN`.

## Important APIs/Data Structures
`struct ec_event` represents a variable-length event with size, type, and 16-bit event words. `struct ec_event_queue` is a circular queue of event pointers. `struct event_device_data` owns the queue, spinlock, wait queue, cdev/device, existence flag, and single-open availability flag.

## Control Flow
Module init registers a class, allocates a char-device major, and registers the ACPI platform driver. Probe allocates a minor with IDA, allocates device data and queue, initializes the embedded device and cdev, adds `/dev/wilco_eventN`, and installs an ACPI notify handler. The notify handler accepts `0x90`, evaluates `QSET`, validates the returned buffer, splits packed events, copies each into queue storage, overwrites oldest entries when full, and wakes readers.

Reads require a buffer large enough for the maximum event size, block unless opened nonblocking, pop one event, and copy it to userspace. Poll reports readable state or hangup. Remove unregisters the notify handler, deletes the cdev, frees the minor, marks the device nonexistent, wakes waiters, and drops the device reference.

## Dependencies
The driver depends on ACPI notify/evaluate APIs, char devices, IDA minor allocation, spinlocks, wait queues, poll, and userspace copy helpers.

## Integration Points
It matches ACPI `GOOG000D`. Userspace diagnostics daemons consume binary event records from `/dev/wilco_eventN`. Debugfs test-event support can trigger synthetic events through the EC.

## Risks
Only one userspace client can open a device at a time. Queue overflow drops the oldest event. Event parsing trusts the size word after bounding it against maximum words and buffer length. Device lifetime is refcounted through the embedded `struct device`, so open file descriptors can outlive ACPI remove but should see hangup or `-ENODEV`.

## Test/Build Signals
Build with `CONFIG_WILCO_EC_EVENTS`. Test ACPI notify filtering, invalid `QSET` return types/lengths, packed multi-event parsing, queue overflow, blocking and nonblocking reads, poll wakeups, single-open enforcement, and remove while a reader is blocked.
