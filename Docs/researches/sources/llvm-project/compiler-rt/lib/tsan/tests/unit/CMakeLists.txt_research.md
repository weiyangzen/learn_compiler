# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/CMakeLists.txt

## Purpose
This CMake file lists ThreadSanitizer internal unit-test sources and registers them as `TsanUnitTest`.

## Important APIs/data structures
It defines `TSAN_UNIT_TEST_SOURCES` and calls `add_tsan_unittest(TsanUnitTest SOURCES ...)`.

## Control flow
The source list covers dense allocation, flags, intrusive lists, memory management, percentages, shadow mapping, stack traces, sync metadata, trace parts, test main, and vector clocks. The parent macro generates per-architecture tests.

## Dependencies
It depends on the top-level TSan test CMake file for `add_tsan_unittest`, gtest setup, runtime headers, and link flags.

## Integration points
The generated unit test binary validates low-level TSan data structures independently of the public RTL test helpers.

## Risks
Missing a source from this list silently drops coverage. Adding tests that require platform-specific libraries may require parent CMake updates.

## Test/build signals
Successful `TsanUnitTest-<arch>-Test` generation and execution confirms the listed internal unit tests are built.
