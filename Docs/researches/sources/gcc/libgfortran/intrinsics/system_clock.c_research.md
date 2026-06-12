# Research: sources/gcc/libgfortran/intrinsics/system_clock.c

## Purpose
Implements `SYSTEM_CLOCK` for 4-byte and 8-byte integer interfaces, preferring monotonic high-resolution clocks and falling back when necessary.

## Important APIs and Data Structures
- `gf_gettime_mono(...)`: local helper returning seconds, fractional ticks, and tick rate from a monotonic or realtime clock.
- `system_clock_4(...)`, `system_clock_8(...)`: exported intrinsic entry points.
- `weak_gettime`: weak reference workaround for older glibc configurations where `clock_gettime` lived in `librt`.

## Control Flow
On non-MinGW platforms, `gf_gettime_mono` first tries `clock_gettime` with a monotonic clock when available, otherwise falls back to the generic realtime helper from `time_1.h`. `system_clock_4` compresses the tick rate to at most 1000 counts/second to fit the smaller range and wraps overflow into the positive range below `GFC_INTEGER_4_HUGE`; `system_clock_8` keeps the full tick rate and larger count range. On failure, both interfaces return the standard libgfortran error convention of negative huge count with zero rate/max. MinGW uses `GetTickCount` for kind-4 and `QueryPerformanceCounter` for kind-8.

## Dependencies
- `libgfortran.h` for integer limits and export macros.
- `time_1.h` for `gf_gettime`.
- `<limits.h>` and platform clock APIs.
- Build-time feature macros for `clock_gettime`, monotonic clocks, weak references, and MinGW.

## Integration Points
The file depends on the portability layer in `time_1.h` and exposes a standard intrinsic interface that callers expect to be monotonic when possible. It also reflects ABI choices about overflow wrapping and failure sentinels.

## Risks
- The 4-byte interface intentionally downscales resolution, which can surprise code comparing rates between kind variants.
- Fallback to realtime clock loses monotonicity.
- The weak-reference path is subtle and can regress silently if toolchain support changes.

## Test/Build Signals
Key signals are clock source selection, error sentinels when clocks are unavailable, wraparound behavior near integer limits, and divergent Windows vs. POSIX implementations. Build coverage should include systems with and without `clock_gettime` in libc.
