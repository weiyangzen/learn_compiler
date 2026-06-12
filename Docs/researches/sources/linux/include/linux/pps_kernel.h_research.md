# Research: sources/linux/include/linux/pps_kernel.h

## Purpose
Defines the kernel PPS source API for registering pulse-per-second event sources and timestamping assert/clear events.

## Important APIs/data structures
`struct pps_source_info` describes source name, path, allowed mode, optional echo callback, owner, and parent device. `struct pps_event_time` carries real and optionally raw timestamps. `struct pps_device` stores source info, parameters, assert/clear sequences, timestamps, mode, wait queue, id, lookup cookie, device, async queue, and spinlock. APIs include cdev registration helpers, `pps_register_source()`, `pps_unregister_source()`, `pps_event()`, `pps_lookup_dev()`, `timespec_to_pps_ktime()`, `pps_get_ts()`, and `pps_sub_ts()`.

## Control flow
Drivers register a PPS source, capture timestamps with `pps_get_ts()` or hardware data, call `pps_event()` on assert/clear, and unregister at teardown. User space waits on the character device for sequence changes.

## Dependencies
Includes PPS UAPI, cdev, device, timekeeping snapshot APIs, wait queues, fasync, and optional `CONFIG_NTP_PPS` raw timestamps.

## Integration points
Used by serial, GPIO, and other timing sources; integrates with NTP PPS discipline, character devices, and device lookup by cookie.

## Risks
Timestamp accuracy depends on when `pps_get_ts()` is called or how hardware timestamps are adjusted. Delay subtraction must update both real and raw timestamps when NTP PPS is enabled. Spinlock protects event state.

## Test/build signals
Build PPS source drivers with and without `CONFIG_NTP_PPS`. Runtime tests should verify assert/clear sequence updates, poll/read wakeups, timestamp correction, echo callbacks, and unregister cleanup.
