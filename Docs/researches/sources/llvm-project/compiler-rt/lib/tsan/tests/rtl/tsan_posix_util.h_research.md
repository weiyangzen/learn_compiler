# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_posix_util.h

## Purpose
This header provides small POSIX utility declarations used by TSan RTL tests.

## Important APIs/data structures
It includes `<pthread.h>` and contributes POSIX helper types/functions used by the POSIX test utility implementation and tests.

## Control flow
The header itself contains declarations and platform includes; behavior is implemented in related POSIX test source files.

## Dependencies
It depends directly on POSIX pthread headers and is only suitable for UNIX-like test builds.

## Integration points
Included by `tsan_posix.cpp` and `tsan_test_util_posix.cpp` to share pthread helper declarations.

## Risks
Including pthread types in shared test headers must remain guarded by build-system platform selection. Non-POSIX builds should avoid compiling dependents.

## Test/build signals
The RTL CMake file appends POSIX utility implementation only on UNIX. Compile success verifies pthread declarations are available.
