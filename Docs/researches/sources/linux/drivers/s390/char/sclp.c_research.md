# Research: sources/linux/drivers/s390/char/sclp.c

## Purpose
Implements the core Service Call Logical Processor interface. It serializes SCLP requests, handles service-signal interrupts, manages event masks/listeners, dispatches incoming event buffers, and exposes console tuning driver attributes.

## Important APIs/Data Structures
Global state includes request and registration lists, read/init SCCBs, event masks, timers, activation/read/mask/running state machines, and debug traces. Exported APIs are `sclp_add_request()`, `sclp_sync_wait()`, `sclp_register()`, `sclp_unregister()`, `sclp_remove_processed()`, `sclp_deactivate()`, and `sclp_reactivate()`.

## Control Flow
`sclp_init()` allocates SCCBs, checks the interface with an initial mask request, registers reboot and external interrupt handlers, enables service-signal IRQs, and initializes event masks. Requests are queued with optional queue timeouts, started via `servc`, retried on busy, completed by `sclp_interrupt_handler()`, and callbacks are invoked outside the core spinlock. Pending event indicators queue a read-event request, whose callback dispatches event buffers to matching `sclp_register` entries.

## Dependencies
Depends on `sclp.h`, s390 external IRQs, timers, platform driver attributes, reboot notifiers, debug facilities, and low-level `servc`.

## Integration Points
Every SCLP satellite in this subset registers event masks or queues requests through this file. Sysfs driver attributes expose console page/drop/full counters.

## Risks
The core is highly stateful and must avoid duplicate event mask ownership. Callback reentrancy, timeout recovery, and synchronous waiting with timer IRQs disabled are delicate. Mask compatibility mode exists for older QEMU behavior.

## Test/Build Signals
Build requires s390 SCLP definitions. Runtime signals include successful `arch_initcall`, registered service-signal IRQ, event mask response `0x20`, request status transitions, debug trace entries, and sysfs console attributes.
