# Research: sources/gcc/libgomp/config/mingw32/time.c

## Purpose
Provides MinGW implementations of the OpenMP wall-clock timing APIs.

## Important APIs/Data Structures
- `omp_get_wtime()` uses `_ftime` and returns seconds as a `double`.
- `omp_get_wtick()` reports millisecond resolution as `1e-3`.

## Control Flow
- `omp_get_wtime` fills a `_timeb`, then combines whole seconds and milliseconds.
- `omp_get_wtick` is a constant-return function.

## Dependencies
- Includes `libgomp.h`, `<unistd.h>`, and `<sys/timeb.h>`.

## Integration Points
- Exposes standard OpenMP timing entry points for MinGW builds.

## Risks
- Resolution is only milliseconds, which is weaker than monotonic high-resolution clocks on other targets.
- `_ftime` is wall-clock based rather than monotonic.

## Test/Build Signals
- Build signal is `_timeb` availability in the MinGW CRT.
- Runtime signal is that repeated calls are increasing and `omp_get_wtick` matches observed granularity.
