# Research: sources/llvm-project/flang-rt/lib/runtime/time-intrinsic.cpp

## Purpose

`time-intrinsic.cpp` implements Fortran time-related intrinsics and extensions: `CPU_TIME`, `SYSTEM_CLOCK`, `DATE_AND_TIME`, and `ETIME`. It selects platform-specific clock implementations where available and falls back to portable C/POSIX mechanisms.

## Important APIs/Data Structures

- `RTNAME(CpuTime)` returns process or thread CPU time as `double`.
- `RTNAME(SystemClockCount)`, `SystemClockCountRate`, and `SystemClockCountMax` return kind-sensitive clock values.
- `RTNAME(DateAndTime)` fills optional date, time, zone strings and integer values descriptor.
- `RTNAME(Etime)` fills user/system elapsed process time values and scalar total time.
- Helper types `fallback_implementation` and `preferred_implementation` drive overload/SFINAE selection.
- `StoreNegativeHugeAt` and `GmtOffsetHelper` provide kind-dispatched descriptor stores.

## Control Flow

CPU time uses `clock_gettime` with a CPU-time clock when available, otherwise `std::clock`. Failures return a negative value.

`SYSTEM_CLOCK` converts seconds/nanoseconds to deciseconds for kind 1, milliseconds for kinds 2 and 4, and nanoseconds for kinds 8 and higher. Values wrap modulo `HUGE(COUNT)+1`; failures return `-HUGE(COUNT)`.

`DATE_AND_TIME` calls `gettimeofday`, converts to local time, formats fixed-width date/time/zone strings with blank padding, and stores up to eight integer values: year, month, day, UTC offset minutes, hour, minute, second, and millisecond. If data is unavailable, strings are blanked and values are set to `-HUGE`.

`ETIME` obtains user and system CPU time through Windows `GetProcessTimes` or POSIX `times`, writes optional `REAL(4)` array values, and writes optional scalar total time.

## Dependencies

- Runtime descriptor, terminator, and tools APIs support kind validation and descriptor stores.
- `<ctime>`, `<cstdio>`, `<cstdlib>`, `<cstring>`, and `<algorithm>` provide portable time and formatting utilities.
- POSIX builds use `gettimeofday`, `times`, `sysconf`, `clock_gettime`, and `localtime_r`.
- Windows builds use `windows-include.h`, `GetSystemTimePreciseAsFileTime`, `GetDynamicTimeZoneInformation`, and `GetProcessTimes`.
- AIX and macOS have dedicated conditional paths for timezone and `timespec` availability.

## Integration Points

- Lowered intrinsic calls pass source location strings so descriptor validation failures report meaningful locations.
- `DATE_AND_TIME` and `ETIME` store through generic `ApplyIntegerKind` and `ApplyFloatingPointKind`, matching descriptor kind semantics used elsewhere in the runtime.
- Platform abstraction is local to this file, keeping the public ABI stable across OSes.

## Risks

- Timezone offset support is platform-dependent; some systems may return blanks or `-HUGE` for unavailable offset data.
- `SYSTEM_CLOCK` count conversion can overflow intermediate unsigned arithmetic before modulo for very large second counts.
- `DATE_AND_TIME` requires integer values kind other than 1 and rank-one descriptors; invalid descriptors crash.
- `ETIME` only accepts `REAL(4)` values/time descriptors, matching legacy extension expectations but narrower than generic real handling.
- `localtime_r` return value is not checked after `gettimeofday` succeeds.

## Test/Build Signals

- Tests should validate descriptor shape/type checks, string blank padding/truncation, values vector partial extents, and failure sentinel behavior where injectable.
- Platform CI should cover POSIX, Windows, macOS, and AIX-specific conditional compilation where possible.
- `SYSTEM_CLOCK` tests should verify rates and max values by kind 1, 2, 4, 8, and larger kinds.
- `ETIME` tests should isolate process-time values with tolerance rather than exact equality.
