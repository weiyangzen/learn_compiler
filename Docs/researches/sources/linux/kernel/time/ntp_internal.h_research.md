# Research: sources/linux/kernel/time/ntp_internal.h

## Purpose
`ntp_internal.h` declares the internal NTP interfaces used by kernel timekeeping code and hides optional hardware-clock notification support behind configuration guards.

## Important APIs/Data Structures
The header declares `ntp_init()`, `ntp_clear()`, `ntp_tick_length()`, `ntp_get_next_leap()`, `second_overflow()`, `ntp_adjtimex()`, and `__hardpps()`. It also declares `ntp_notify_cmos_timer()` when either generic CMOS update or RTC system-to-hardware-clock synchronization is configured, otherwise providing a no-op inline stub.

## Control Flow
There is no direct runtime control flow beyond the compile-time branch for `ntp_notify_cmos_timer()`. Timekeeping callers can invoke that notification regardless of hardware-clock sync support; the call either reaches the real implementation in `ntp.c` or compiles to an empty inline function.

## Dependencies
The header relies on declarations for `ktime_t`, `time64_t`, `struct __kernel_timex`, `struct timespec64`, and `struct audit_ntp_data` from surrounding include context. It has its own include guard and does not include heavy dependencies itself.

## Integration Points
`ntp.c` provides the implementations. Timekeeping internals use these declarations to initialize NTP state, clear it after major time changes, query tick length, process second overflow, obtain leap-second deadlines, and route adjtimex/PPS data.

## Risks
Because the header does not include all type definitions itself, include order matters for files that include it. The no-op `ntp_notify_cmos_timer()` stub is intentional; callers must not rely on hardware-clock synchronization side effects unless the corresponding configs are enabled.

## Test/Build Signals
The main build signal is successful compilation across configurations with and without `CONFIG_GENERIC_CMOS_UPDATE` or `CONFIG_RTC_SYSTOHC`. Functional signals are indirect through timekeeping users of the declared NTP APIs and through the absence or presence of CMOS/RTC sync behavior.
