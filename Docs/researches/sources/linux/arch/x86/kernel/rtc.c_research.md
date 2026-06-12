# Research: sources/linux/arch/x86/kernel/rtc.c

## Purpose
- Provides x86 CMOS/RTC wallclock helpers, exported low-level CMOS accessors, and fallback registration of the `rtc_cmos` platform device when firmware/platform code did not do so.

## Important APIs/Data Structures
- Locks: `rtc_lock` and, on 32-bit, `cmos_lock`.
- Time APIs: `mach_set_cmos_time()`, `mach_get_cmos_time()`, `update_persistent_clock64()`, `read_persistent_clock64()`.
- Raw accessors: `rtc_cmos_read()`, `rtc_cmos_write()`.
- Static fallback device description: `rtc_resources[]`, `rtc_device`, `add_rtc_cmos()`.

## Control Flow
- `mach_set_cmos_time()` converts seconds to `struct rtc_time`, validates it, and writes the RTC through `mc146818_set_time()`.
- `mach_get_cmos_time()` rejects pm-trace-poisoned RTC state, reads the CMOS time with timeout handling, and returns a zeroed timespec on failure.
- Raw CMOS reads/writes use the lock-prefix/suffix helpers around RTC index/data port accesses.
- `add_rtc_cmos()` skips registration if a platform device already exists or if `x86_platform.legacy.rtc` says no RTC is expected; otherwise it registers the fallback device.

## Dependencies
- Depends on MC146818 RTC helpers, pm-trace RTC conventions, `x86_platform` wallclock hooks, and platform-device infrastructure.

## Integration Points
- Supplies the arch wallclock backend used by generic persistent-clock code.
- The fallback `rtc_cmos` device ensures the standard RTC driver still binds on plain PC-like systems.

## Risks
- RTC values can be invalid or deliberately clobbered by PM trace, so callers must tolerate zeroed timestamps.
- CMOS index/data access is concurrency-sensitive, especially on 32-bit where NMI-safe ownership rules exist.

## Test/Build Signals
- `EXPORT_SYMBOL` on the locks and raw CMOS accessors indicates other x86 code consumes these primitives.
- `device_initcall(add_rtc_cmos)` and the fallback-device info log are the main runtime signals.

