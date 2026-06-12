# Research: sources/linux/include/linux/timekeeper_internal.h

## Purpose
Defines internal timekeeper read bases and full timekeeper state used by core timekeeping and vsyscall/VDSO update code.

## Important APIs/Data Structures
`enum timekeeper_ids` identifies the core and optional auxiliary timekeepers. `struct tk_read_base` stores clocksource readout state for fast monotonic or realtime reads. `struct timekeeper` stores monotonic/raw bases, realtime seconds, offsets for realtime/boottime/TAI/AUX, coarse nanoseconds, clocksource conversion data, sequence counters, NTP interval/error state, leap-second state, and TAI offset.

## Control Flow
Timekeeping update code advances cycle intervals, updates offsets, NTP error, leap-second state, and read bases. Fast read paths use `tk_read_base`, while update hooks refresh vsyscall or auxiliary VDSO data when configured.

## Dependencies
The header depends on clocksources, jiffies, time types, `CONFIG_POSIX_AUX_CLOCKS`, `CONFIG_GENERIC_TIME_VSYSCALL`, and `CONFIG_GENERIC_GETTIMEOFDAY`.

## Integration Points
Core timekeeping, clocksource switching, NTP discipline, suspend/resume offset handling, VDSO/vsyscall updates, and auxiliary clocks integrate through this internal structure.

## Risks
The header warns it should only be included by vsyscall or timekeeping internals. Cacheline layout is performance-sensitive. Offset fields have subtle semantics; `wall_to_monotonic` is not boottime.

## Test/Build Signals
Build timekeeping with VDSO/vsyscall and auxiliary-clock permutations. Runtime tests should cover clocksource changes, NTP adjustment, leap seconds, suspend/resume offsets, and fast time read consistency.
