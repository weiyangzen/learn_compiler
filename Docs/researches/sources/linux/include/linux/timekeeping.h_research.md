# Research: sources/linux/include/linux/timekeeping.h

## Purpose
Declares the public kernel timekeeping API for reading, setting, converting, snapshotting, and cross-timestamping system clocks.

## Important APIs/Data Structures
APIs include timekeeping init, wall-clock setters, `ktime_get*()` families for monotonic, realtime, boottime, TAI, raw, coarse, fast, and timespec forms; RTC/persistent-clock hooks; sleep-time injection; auxiliary-clock helpers; and cross-timestamp functions. Data structures include `system_time_snapshot`, `system_device_crosststamp`, and `system_counterval_t`.

## Control Flow
Callers select the required clock base and precision, then use inline wrappers that delegate to offset-based `ktime_get_with_offset()` or coarse variants. Cross-timestamping obtains a device counter and system snapshot, validates clocksource identity, and fills synchronized timestamps.

## Dependencies
The header depends on errno, clocksource IDs, and ktime/time64 helpers. Auxiliary clock APIs depend on `CONFIG_POSIX_AUX_CLOCKS`.

## Integration Points
Schedulers, filesystems, drivers, PTP/device timestamping, RTC code, persistent clocks, syscalls, and VDSO-facing fast read paths consume this API.

## Risks
Choosing the wrong clock base changes suspend and wall-clock semantics. Fast accessors can be called from constrained contexts but may have weaker guarantees during clocksource changes. Cross-timestamps require comparable clocksource IDs.

## Test/Build Signals
Tests should compare monotonic/realtime/boottime/raw/TAI behavior, coarse vs fine reads, suspend/resume effects, persistent clock reads/updates, cross-timestamp validation, and auxiliary-clock stubs.
