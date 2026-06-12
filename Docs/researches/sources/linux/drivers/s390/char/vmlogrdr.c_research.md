# Research: sources/linux/drivers/s390/char/vmlogrdr.c

## Purpose
`vmlogrdr.c` implements character devices for reading z/VM system service records from LOGREC, ACCOUNT, and SYMPTOM services over IUCV. It can automatically enable/disable z/VM recording, purge queues, expose service attributes, and deliver records to userspace with length and end-of-record markers.

## Important APIs/Data Structures
`struct vmlogrdr_priv_t` stores each service's z/VM service name, internal device name, recording name, IUCV path, connection flags, pending message metadata, receive counter, per-service page buffer, sysfs policy flags, and device objects. `sys_ser[]` declares the three supported services and their minor numbers. `vmlogrdr_iucv_handler` provides path-complete, path-severed, and message-pending callbacks. Device and driver attributes expose `autopurge`, `purge`, `autorecording`, `recording`, and `recording_status`.

## Control Flow
Module init requires z/VM, detects whether recording commands need class A/B `QID *`, allocates a character major, registers with IUCV, registers a driver and class, allocates one page buffer per service, creates service devices, and registers the cdev range. Open rejects nonblocking mode and multiple opens per service, optionally starts recording with purge, allocates/connects an IUCV path, and waits for connection completion or sever. Message-pending interrupts copy metadata, increment `receive_ready`, and wake readers.

Read loops until a service buffer contains data. `vmlogrdr_receive_data()` receives either a new record or a residual continuation through IUCV, prepends a record length on the first fragment, appends the `EOR` fence after the final fragment, and exposes the buffer in chunks to userspace. Release severs the path, optionally stops recording and purges, and clears the in-use flag.

## Dependencies
The driver depends on z/VM detection and CP commands, IUCV path/message APIs, Linux cdev/class/device/sysfs APIs, wait queues, spinlocks, atomics, page allocation with DMA flags, and user-copy helpers.

## Integration Points
It integrates with z/VM system services named `*LOGREC`, `*ACCOUNT`, and `*SYMPTOM`. Userspace reads `/dev` class devices created under `vmlogrdr_class` and controls recording behavior through IUCV device sysfs attributes. CP `RECORDING` commands coordinate with z/VM recording queues.

## Risks
IUCV callbacks and readers share per-service state; locking covers connection metadata but buffer fields are updated in process context and must remain single-open. Record fragmentation uses one page minus metadata and must correctly track residual lengths and `receive_ready`. Automatic purge is useful for VM performance but can discard queued records. CP command parsing for class A/B privilege is string-based. Connection severing wakes both open and read paths to avoid hangs.

## Test/Build Signals
Build coverage requires IUCV and z/VM CP command support. Runtime signals include driver refusing to load outside z/VM, creation of three service devices, single-open enforcement, successful IUCV connection to each service, reads returning length-prefixed records ending with `EOR`, sysfs toggles changing recording behavior, purge commands completing, and clean unregister/cdev/device cleanup on module exit.
