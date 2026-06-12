# Research: sources/linux/include/linux/pps_gen_kernel.h

## Purpose
Defines the in-kernel API for PPS generator devices that can generate pulse-per-second events.

## Important APIs/data structures
`PPS_GEN_MAX_SOURCES` limits registered generator sources. `struct pps_gen_source_info` describes a generator with system-clock usage, `get_time`, `enable`, owner, and parent device. `struct pps_gen_device` stores source info, enabled state, event/sequence counters, wait queue, cdev, device, async queue, and spinlock. APIs include `pps_gen_register_source()`, `pps_gen_unregister_source()`, and `pps_gen_event()`.

## Control flow
A generator driver registers source info, user space enables pulse generation through the PPS generator device, the driver reports events with `pps_gen_event()`, and unregisters on teardown.

## Dependencies
Includes PPS generator UAPI, cdev, device, wait queues, fasync, spinlocks, modules, and timespec64.

## Integration points
Connects hardware or system-clock PPS generators to character devices and event notification mechanisms.

## Risks
Event and sequence updates must be protected by the spinlock. `get_time` and `enable` callbacks define hardware semantics and must remain valid until unregister completes.

## Test/build signals
Build PPS generator drivers. Runtime signals include source registration, enable/disable behavior, event sequence increments, blocking read/poll wakeups, and async notification.
