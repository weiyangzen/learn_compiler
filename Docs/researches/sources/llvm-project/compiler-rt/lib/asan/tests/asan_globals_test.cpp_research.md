# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_globals_test.cpp

## Purpose
This file defines global arrays of many sizes and a helper function that intentionally reads around them. It supplies global-variable fixtures used by ASan global redzone tests.

## Important APIs/Data Structures
Global symbols include `glob1` through `glob17`, plus `glob1000`, `glob10000`, and `glob100000`. The exported function `GlobalsTest(int zero)` performs address computations and accesses around these globals.

## Control Flow
`GlobalsTest()` uses the `zero` parameter to keep offsets dynamic, touches valid global elements, and then performs accesses intended to trigger global left/right redzone diagnostics when called by tests.

## Dependencies
It includes `asan_test_utils.h`, depends on ASan global instrumentation, and exports globals declared in `asan_test_utils.h`.

## Integration Points
It is part of `ASAN_INST_TEST_SOURCES` and supports tests in `asan_test.cpp` and interface/global diagnostics tests that expect named global variables.

## Risks
Changes to symbol names, sizes, or linkage will break tests that match ASan report text. Compiler optimization must not fold away the access patterns.

## Test/Build Signals
Successful build into the instrumented ASan test binary and passing global redzone tests such as `GlobalTest` and `GlobalStringConstTest` indicate this fixture remains valid.
