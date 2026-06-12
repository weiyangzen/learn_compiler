# Research: sources/linux/tools/thermal/lib/uptimeofday.c

## Purpose
This file provides helpers for converting wall-clock time into milliseconds since boot-like uptime and for converting milliseconds into `timespec`. It is used by thermal sampling output and timers.

## Important APIs/Data Structures
Public functions are `uptimeofday_init()`, `getuptimeofday_ms()`, and `msec_to_timespec()`. Static state stores `__offset` and a reusable `struct timeval __tv`.

## Control Flow
`uptimeofday_init()` reads system uptime via `sysinfo()`, samples current wall-clock time with `gettimeofday()`, and computes an offset. `getuptimeofday_ms()` samples current wall-clock time and subtracts the offset to produce milliseconds. `msec_to_timespec()` splits milliseconds into seconds and nanoseconds.

## Dependencies
It depends on `sysinfo()`, `gettimeofday()`, `struct timespec`, and the umbrella `thermal-tools.h`.

## Integration Points
Thermometer uses `uptimeofday_init()` before sampling and `getuptimeofday_ms()` when writing temperature capture rows. Timer setup uses `msec_to_timespec()`.

## Risks
Using wall-clock time means clock adjustments can affect readings after initialization. Static state is process-global. `msec_to_timespec()` accepts `int`, so very large durations can overflow before conversion.

## Test/Build Signals
Runtime success is `uptimeofday_init()` returning zero and sampled timestamps increasing in thermometer output. Build success depends on available sysinfo/time headers.
