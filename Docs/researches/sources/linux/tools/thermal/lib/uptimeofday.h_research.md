# Research: sources/linux/tools/thermal/lib/uptimeofday.h

## Purpose
This header declares uptime/time helper APIs for thermal tools.

## Important APIs/Data Structures
It declares `uptimeofday_init()`, `getuptimeofday_ms()`, and `msec_to_timespec()`, and includes sysinfo/time headers for related structures.

## Control Flow
There is no runtime control flow in the header. It establishes that users initialize offset state before reading uptime-like milliseconds.

## Dependencies
The implementation is in `uptimeofday.c` and depends on system time APIs. Callers need `struct timespec` visibility through included headers.

## Integration Points
Included by `thermal-tools.h` and used by thermometer for sampling timestamps and timer intervals.

## Risks
The header does not enforce initialization before `getuptimeofday_ms()`. Duration type is `int`, which constrains timer interval range.

## Test/Build Signals
Build success confirms declarations match the implementation. Runtime success is monotonic-looking millisecond timestamps during sampling.
