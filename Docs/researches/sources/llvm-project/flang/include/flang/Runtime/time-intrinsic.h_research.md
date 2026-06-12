# Research: sources/llvm-project/flang/include/flang/Runtime/time-intrinsic.h

## Purpose
Declares runtime support for time-related Fortran intrinsics and extensions, including CPU time, wall clock, system clock, date/time fields, and elapsed/user/system time.

## Important APIs/Data Structures
- `CpuTime()` and `Timef()` return double precision time values.
- `SystemClockCount`, `SystemClockCountRate`, and `SystemClockCountMax` return 64-bit values parameterized by integer kind.
- `DateAndTime` fills optional character buffers and optional `values` descriptor.
- `Etime` fills optional values/time descriptors.

## Control Flow
Lowering calls separate `SYSTEM_CLOCK` entry points for each optional result argument and converts returned values to actual argument types. `DATE_AND_TIME` passes raw character buffers and lengths plus optional values descriptor.

## Dependencies
Includes `entry-names.h`, `<cinttypes>`, and `<cstddef>`.

## Integration Points
Used by lowering for `CPU_TIME`, `SYSTEM_CLOCK`, `DATE_AND_TIME`, and extension `ETIME`/`TIMEF` style calls. It integrates with descriptor handling for array result values.

## Risks
Clock source availability, precision, wraparound, integer kind conversion, and platform time-zone formatting are portability risks. Character buffer lengths for date/time/zone must match standard field sizes.

## Test/Build Signals
Tests should check monotonicity where required, count/rate/max consistency, integer kind conversion, date/time/zone field lengths, optional argument combinations, and `Etime` descriptor outputs.
