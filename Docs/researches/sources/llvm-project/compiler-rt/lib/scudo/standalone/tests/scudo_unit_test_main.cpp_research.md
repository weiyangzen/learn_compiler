# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/scudo_unit_test_main.cpp

## Purpose
This file provides the non-Fuchsia Scudo unit test main and default allocator options used by wrapper and allocator tests.

## Important APIs/Data Structures
`EnableMemoryTaggingIfSupported` checks `scudo::archSupportsMemoryTagging`, `systemDetectsMemoryTagFaultsTestOnly`, and `enableSystemMemoryTaggingTestOnly`. The global `UseQuarantine` controls the returned string from exported `__scudo_default_options`. `main` initializes GoogleTest and runs all tests unless `SCUDO_NO_TEST_MAIN` is defined.

## Control Flow
Memory tagging is enabled before the global allocator can disable it permanently. `__scudo_default_options` returns mismatch-check options with either quarantine enabled at small sizes or quarantine omitted when `UseQuarantine` is false. `main` repeats memory-tagging setup, initializes gtest, and returns `RUN_ALL_TESTS()`.

## Dependencies
The file includes `memtag.h` and `tests/scudo_unit_test.h`. It depends on GoogleTest when a local main is required.

## Integration Points
Wrapper tests can initialize the global Scudo allocator before `main`, so exported default options and early memory-tag setup are critical integration points. The `UseQuarantine` flag gives specific tests control over global quarantine behavior without editing the option string in each test.

## Risks
Global process state is affected before and during test initialization. If memory tagging support detection or default options change, wrapper tests can become flaky or lose mismatch/quarantine coverage.

## Test/Build Signals
Successful linkage confirms the exported `__scudo_default_options` and main setup are compatible with the test binary. Runtime behavior is visible indirectly through wrapper and combined allocator tests.
