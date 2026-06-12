# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/harness.cpp

## Purpose
This file implements shared helper functions and parameterized-test instantiations for GWP-ASan tests.

## Important APIs/Data Structures
Defines `AllocateMemory`, `DeallocateMemory`, `DeallocateMemory2`, `TouchMemory`, `CheckOnlyOneGwpAsanCrash`, and instantiates `BacktraceGuardedPoolAllocator` and death-test variants for recoverable/nonrecoverable modes.

## Control Flow
Helper functions perform allocation, deallocation, and volatile memory touches with `optnone` to preserve stack frames. `CheckOnlyOneGwpAsanCrash` searches a captured report buffer for exactly one GWP-ASan error marker. Test-suite instantiation differs on Fuchsia, where recoverable mode is not supported.

## Dependencies
Depends on `tests/harness.h` and standard string support.

## Integration Points
Backtrace, recoverable, and never-allocated tests use these helpers to produce recognizable crash reports. Parameterization controls which tests run in recoverable versus death-test mode.

## Risks
Backtrace tests rely on helper names appearing in traces; optimizer attributes are important. Fuchsia/generic gtest parameterization must stay aligned with platform signal-handler capability.

## Test/Build Signals
If reports contain duplicate crash banners, `CheckOnlyOneGwpAsanCrash` fails. Missing instantiations would show as uninstantiated parameterized test warnings or absent coverage.
