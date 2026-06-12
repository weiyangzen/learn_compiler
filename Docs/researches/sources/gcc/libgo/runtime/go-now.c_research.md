# Research: sources/gcc/libgo/runtime/go-now.c

## Purpose
This file implements `runtime.walltime` by returning realtime seconds and nanoseconds from libc.

## Important APIs/Data Structures
The exported symbol is `now`, aliased to `runtime.walltime`, and it returns a small `struct walltime_ret { int64_t sec; int32_t nsec; }`.

## Control Flow
The function calls `clock_gettime(CLOCK_REALTIME, &ts)`, copies the results into the return struct, and returns it by value.

## Dependencies
It depends on POSIX realtime clocks and the runtime symbol alias mechanism.

## Integration Points
This is the wall-clock counterpart to `go-nanotime.c`’s monotonic source. Higher-level time and runtime code uses it when actual clock time, not elapsed monotonic duration, is required.

## Risks
As with `go-nanotime.c`, the code does not check `clock_gettime` errors. Wall-clock jumps from NTP or manual changes also make this unsuitable for elapsed-time logic, so correct caller choice matters.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
