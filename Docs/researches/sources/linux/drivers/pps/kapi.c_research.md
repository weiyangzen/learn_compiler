# Research: sources/linux/drivers/pps/kapi.c

## Purpose
This file implements the PPS kernel API used by PPS source drivers. It registers and unregisters PPS sources and records PPS assert/clear events into the core state visible to userspace and optional kernel consumers.

## Important APIs/Data Structures
The exported APIs are `pps_register_source()`, `pps_unregister_source()`, and `pps_event()`. `struct pps_source_info` describes source capabilities, name, path, owner, device, and optional echo callback. `struct pps_device` stores parameters, timestamps, sequence counters, wait queues, and locks. `pps_add_offset()` applies configured timestamp offsets; `pps_echo_client_default()` is the fallback echo callback.

## Control Flow
Registration validates default parameters against source capabilities and requires a time format, allocates a PPS device, initializes API version and default mode, installs a default echo callback if needed, initializes wait queue and spinlock, then delegates character-device registration to `pps_register_cdev()`. `pps_event()` validates event type, converts the timestamp, enters the device spinlock, optionally echoes, updates assert and/or clear timestamp and sequence counters according to current parameters, calls the kernel consumer hook, wakes blocking readers, and sends fasync notification when an event was captured. Unregistration removes any kernel-consumer binding and unregisters the character device.

## Dependencies
The file depends on PPS kernel headers, the core char-device functions in `pps.c`, the kernel-consumer abstraction in `kc.h`, spinlocks, wait queues, fasync support, and timestamp conversion helpers.

## Integration Points
All PPS clients in this subset register sources and report events through this API. The PPS core character device and sysfs surfaces expose the state maintained here. If `CONFIG_NTP_PPS` is enabled, captured events may feed `hardpps()` through `pps_kc_event()`.

## Risks
`pps_event()` uses `BUG_ON()` if called without an assert or clear event bit, so client drivers must validate event flags. Echo callbacks are invoked while holding the PPS device spinlock, so callbacks must be fast and non-sleeping. Registration rejects sources without a time format or with unsupported default parameters.

## Test/Build Signals
Build signals are exported PPS symbols and successful linking of client modules. Runtime signals include creation of `ppsN` devices, sequence counter increments after client events, blocking `PPS_FETCH` wakeups, fasync delivery, and optional default echo log messages.
