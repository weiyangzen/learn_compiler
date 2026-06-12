# Research: sources/llvm-project/flang/lib/Testing/fp-testing.cpp

## Purpose
Provides RAII control of the host floating-point environment for tests that need deterministic exception flags and rounding modes.

## Important APIs/Data Structures
Key type is `ScopedHostFloatingPointEnvironment`; methods clear/current flags and set rounding. It maps Flang `RealFlags` and `Rounding` concepts onto platform floating-point control APIs, with SSE MXCSR handling on x86.

## Control Flow
Construction captures the original host environment and configures a test-friendly state. Test code can clear flags, run floating-point operations, query current flags, and set rounding. Destruction restores the saved environment.

## Dependencies
Depends on `flang/Testing/fp-testing.h`, LLVM errno helpers, C floating-point environment headers, and optionally `<xmmintrin.h>` for SSE state. It is built into `NonGTestTesting`.

## Integration Points
Used by numeric evaluation/runtime tests that validate folding, rounding, exceptions, or IEEE behavior without pulling in GTest.

## Risks
Risks are host portability and incomplete restoration of both x87 and SSE state. Tests may be flaky on platforms with different floating-point exception support or unavailable rounding modes.

## Test/Build Signals
Build signal is `NonGTestTesting` compiling on the host. Test signal is numeric non-GTest suites passing consistently across platforms.
