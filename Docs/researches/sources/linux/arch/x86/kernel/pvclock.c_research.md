# Research: sources/linux/arch/x86/kernel/pvclock.c

## Purpose
This file provides shared x86 paravirtual clock logic used by hypervisors such as KVM and Xen. It turns pvclock structures into monotonic time values, wallclock timestamps, and vDSO-visible pointers.

## Important APIs/Data Structures
The main APIs are `pvclock_set_flags()`, `pvclock_tsc_khz()`, `pvclock_touch_watchdogs()`, `pvclock_resume()`, `pvclock_read_flags()`, `pvclock_clocksource_read()`, `pvclock_clocksource_read_nowd()`, `pvclock_read_wallclock()`, and `pvclock_set/get_pvti_cpu0_va()`. State is held in `valid_flags`, `pvti_cpu0_va`, and the atomic monotonic floor `last_value`.

## Control Flow
Versioned reads use `pvclock_read_begin()`/`pvclock_read_retry()` to sample a consistent hypervisor-written structure. `__pvclock_clocksource_read()` computes nanoseconds from the current TSC, optionally clears `PVCLOCK_GUEST_STOPPED` while touching watchdogs, and enforces monotonicity with `last_value` when the hypervisor has not promised stable TSC behavior. `pvclock_read_wallclock()` combines a versioned wallclock base with the clocksource delta to produce a normalized `timespec64`.

## Dependencies
It depends on the pvclock ABI, ordered TSC reads, watchdog subsystems, vDSO clock mode tracking, and fixmap/vsyscall structures.

## Integration Points
Clocksource code, hypervisor time drivers, and the vDSO PVCLOCK path all use these helpers. The exported CPU0 pvti pointer is specifically for user-visible fast time access.

## Risks
Monotonicity across vCPUs is synthesized in software when the hypervisor cannot guarantee stable TSC behavior, so bugs here can create time regressions. The wallclock format is also limited by a 32-bit seconds field, which the file explicitly notes.

## Test/Build Signals
Runtime signals are stable guest timekeeping, watchdog behavior after guest-stop events, and correct vDSO pvclock reads after resume.
