# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/commands/penalty/expect_watch_type.cpp

## Purpose
Dexter feature test expected to exercise a penalty-producing mismatch or diagnostic path. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: Doubled, GetVal, static_doubler, main, int.
- C/C++ types detected: T, Doubled.
- Dexter command APIs exercised: DexLabel, DexExpectWatchType.
- test directives: UNSUPPORTED: system-darwin; RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: not %dexter_regression_test_run --binary %t -- %s | FileCheck %s; CHECK: expect_watch_type.cpp:.
- configuration keys touched: result.

## Control Flow
- Runtime control starts in the detected function bodies, usually main or a small helper called by main, to create a predictable debug trace.
- Dexter scans comments for command invocations, sets breakpoints/watch expectations, and compares them with debugger observations.
- lit consumes RUN/REQUIRES/XFAIL-style directives before invoking the compiler, debugger, or FileCheck pipeline.

## Dependencies
- depends on lit substitution variables and debugger/compiler tools referenced by RUN lines
- depends on Dexter command parsing and debugger-state comparison logic

## Integration Points
- Integrated through Dexter feature-test discovery and LLVM lit execution.

## Risks
- Expected-failure diagnostics are brittle if parser wording, line numbers, or scoring changes.
- Debug value rendering can vary by compiler optimization, target ABI, and debugger version.

## Test/Build Signals
- Embedded test signals: UNSUPPORTED: system-darwin; RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: not %dexter_regression_test_run --binary %t -- %s | FileCheck %s; CHECK: expect_watch_type.cpp:.
- Dexter command coverage includes: DexLabel, DexExpectWatchType.
