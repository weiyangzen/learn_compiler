# Research: sources/llvm-project/libc/src/__support/time/linux/clock_gettime.cpp

## Purpose
Implements internal Linux `clock_gettime`, preferring vDSO and falling back to syscalls.

## Important APIs/Data Structures
Implements `internal::clock_gettime(clockid_t, timespec *)`. Uses `vdso::TypedSymbol` for `ClockGetTime` or `ClockGetTime64` and `__kernel_timespec` for time64 fallback.

## Control Flow
If `SYS_clock_gettime` exists, it tries vDSO then syscall with the user `timespec`. If only `SYS_clock_gettime64` exists, it uses vDSO/syscall with kernel timespec and copies results into user `timespec`. Negative returns become `Error(-ret)`.

## Dependencies
Depends on clock types, Linux vDSO support, syscall support, common/error support, config macros, and Linux time types when needed.

## Integration Points
Provides the Linux backend for clock conversion, monotonicity, public clock APIs, and timed synchronization.

## Risks
Correctness depends on matching `time_t` size for time64 syscalls. vDSO symbol resolution must be reliable, and error translation assumes negative syscall-style returns.

## Test/Build Signals
Tests should cover common clocks, unsupported clock IDs, vDSO-present and vDSO-absent paths, and 32-bit time64 builds.
