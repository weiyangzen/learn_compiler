# Research: sources/llvm-project/compiler-rt/lib/tsan/CMakeLists.txt

## Purpose
Top-level CMake entry for building ThreadSanitizer runtime support and optional tests/libc++ instrumentation.

## Important APIs/Data Structures
Key variables and targets include `TSAN_CFLAGS`, `COMPILER_RT_TSAN_DEBUG_OUTPUT`, the `rtl` subdirectory, optional `libcxx_tsan`, and optional `tests` subdirectory.

## Control Flow
The script starts from sanitizer common flags, prefers `-fPIE` except on FreeBSD, disables RTTI, optionally enables debug output, then delegates runtime construction to `rtl`. It conditionally builds libc++ with `-fsanitize=thread` and includes tests when requested.

## Dependencies
Depends on compiler-rt CMake helpers, sanitizer common flags, supported arch lists, libc++ paths, and test-compiler settings.

## Integration Points
Integrates TSan into the compiler-rt build as the parent of runtime, tests, and instrumented libc++ artifacts.

## Risks
The `-fPIE` choice is performance-sensitive and platform-specific. Optional libc++ build requires exact path and compiler conditions.

## Test/Build Signals
Build signals are successful `tsan` runtime generation, optional `libcxx_tsan` target, and `check-tsan` when tests are enabled.
