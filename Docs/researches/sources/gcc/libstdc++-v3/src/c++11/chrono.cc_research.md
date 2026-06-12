# Research: sources/gcc/libstdc++-v3/src/c++11/chrono.cc

## Purpose
Provides out-of-line implementations of `std::chrono::system_clock::now()` and `steady_clock::now()` for libstdc++.

## Important APIs/data structures
- `system_clock::is_steady` and `steady_clock::is_steady` constexpr definitions.
- Exported methods: `system_clock::now()` and `steady_clock::now()`.
- Compile-time feature macros choose between `clock_gettime`, `syscall(SYS_clock_gettime)`, `gettimeofday`, or `std::time`.

## Control flow
- `system_clock::now()` prefers realtime clock support, then `gettimeofday`, then falls back to `std::time(0)`.
- Each branch converts the OS time structure into the appropriate chrono duration and returns a `time_point`.
- `steady_clock::now()` prefers `CLOCK_MONOTONIC`; otherwise it degrades to `system_clock::now().time_since_epoch()`.

## Dependencies
- `<chrono>` plus platform headers `sys/time.h`, `unistd.h`, and `sys/syscall.h` under feature guards.
- Depends on configuration macros from `<bits/c++config.h>`.

## Integration points
- Built into the C++11 runtime convenience library.
- Provides core chrono runtime behavior consumed by all clock users in libstdc++ and dependent programs.

## Risks
- Fallback paths reduce precision or monotonicity guarantees on weaker platforms.
- Syscall-based `clock_gettime` paths ignore return codes and assume configuration guarantees availability.

## Test/build signals
- Included in `src/c++11/Makefile.am` source list.
- Runtime validation comes from chrono tests that compare clock availability, monotonic behavior, and basic conversion semantics on configured targets.
