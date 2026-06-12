# Research: sources/linux/include/linux/time32.h

## Purpose
Declares legacy 32-bit time ABI structures and conversion helpers for interfaces that still use old `time_t` layouts.

## Important APIs/Data Structures
`struct old_itimerspec32`, `struct old_utimbuf32`, and `struct old_timex32` mirror legacy 32-bit layouts. APIs convert old timespec, itimerspec, and timex data to/from `timespec64` and `__kernel_timex`. `ns_to_kernel_old_timeval()` converts nanoseconds to the old timeval representation.

## Control Flow
Compatibility syscall paths copy old 32-bit ABI structures from userspace, convert to 64-bit kernel time types, run common logic, then convert results back.

## Dependencies
The header includes `time64.h`, `timex.h`, and VDSO time32 definitions.

## Integration Points
Compat syscalls, old timer APIs, utime APIs, and adjtimex compatibility paths use these declarations during the 2038 migration boundary.

## Risks
The file explicitly documents 2038-overflow-prone interfaces. New code should avoid these helpers unless servicing legacy ABI. Reserved padding in `old_timex32` must preserve ABI layout.

## Test/Build Signals
Compat builds should verify structure sizes and conversion routines. Runtime tests should cover boundary dates, negative or invalid times, old itimerspec round trips, and adjtimex compatibility.
