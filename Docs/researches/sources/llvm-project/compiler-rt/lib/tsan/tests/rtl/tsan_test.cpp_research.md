# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_test.cpp

## Purpose
This file provides the TSan RTL test main and a basic function-call instrumentation test.

## Important APIs/data structures
It uses gtest, `ThreadSanitizer` fixture, `ScopedThread`, TSan interface calls, `run_tests`, and `main`. It defines small `foo` and `bar` functions used as synthetic call PCs.

## Control flow
The `FuncCall` test sends function entry/exit events through a helper thread and the main thread. `run_tests` initializes gtest and runs all tests. `main` calls `TestMutexBeforeInit` before normal test execution to cover pre-initialization behavior.

## Dependencies
It depends on `tsan_interface.h`, `tsan_test_util.h`, and gtest.

## Integration points
This file is the executable entry for the RTL test binary and validates the basic function tracing path used later by report stack reconstruction.

## Risks
Pre-initialization testing can be sensitive to global runtime startup order. Function-call event expectations depend on helper event sequencing.

## Test/build signals
Successful execution of the RTL binary starts here. Failures in `main` or `run_tests` block the entire suite.
