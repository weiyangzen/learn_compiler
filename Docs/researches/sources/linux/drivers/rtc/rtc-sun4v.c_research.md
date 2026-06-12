# Research: sources/linux/drivers/rtc/rtc-sun4v.c

## Purpose
This file implements a hypervisor-backed RTC driver for SUN4V systems. It exposes read and set time through SUN4V TOD hypercalls.

## Important APIs and Data Structures
The main helpers are `hypervisor_get_time()` and `hypervisor_set_time()`, which wrap `sun4v_tod_get()` and `sun4v_tod_set()`. `sun4v_rtc_ops` provides `read_time` and `set_time`.

## Control Flow
Probe allocates an RTC device, assigns operations, sets range to `U64_MAX`, stores driver data, and registers the RTC. Reads call the hypervisor get helper, retrying `HV_EWOULDBLOCK` up to 10000 times with 100 microsecond delays, then convert seconds to `rtc_time`. Writes convert `rtc_time` to seconds and call the set helper with the same retry behavior. Unsupported hypercalls return warnings and failure codes for set, while get returns zero on failure.

## Dependencies
The driver depends on SPARC SUN4V hypervisor interfaces from `asm/hypervisor.h`, platform device registration for `rtc-sun4v`, delay helpers, and the RTC core. It is registered with `builtin_platform_driver_probe()`.

## Integration Points
The integration point is the SUN4V hypervisor time-of-day service. The Linux RTC core sees a normal RTC with read and set methods, but no alarm or IRQ capabilities.

## Risks
`hypervisor_get_time()` returns zero on timeout or unsupported TOD service, which may look like a valid Unix epoch time to callers. Retry behavior can spend up to about one second in busy retry. There is no alarm, wake, or PM logic in the driver.

## Test and Build Signals
Build on SUN4V-capable SPARC configurations. Runtime signals include successful hypervisor read/write, warning messages on unsupported TOD operations, correct propagation of `-EAGAIN` and `-EOPNOTSUPP` from set-time, and absence of alarm features.
