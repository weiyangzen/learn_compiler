# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/commands/perfect/unreachable_not_cmd_lineno.cpp

## Purpose
Dexter feature test expected to model a passing or perfect command/debugger scenario. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- Dexter command APIs exercised: DexLabel, DexUnreachable.
- test directives: UNSUPPORTED: system-darwin; RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: %dexter_regression_test_run --binary %t -- %s | FileCheck %s; CHECK: unreachable_not_cmd_lineno.cpp:.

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
- Primary risk is fixture brittleness: small source-line or directive changes can alter the expected debug trace.

## Test/Build Signals
- Embedded test signals: UNSUPPORTED: system-darwin; RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: %dexter_regression_test_run --binary %t -- %s | FileCheck %s; CHECK: unreachable_not_cmd_lineno.cpp:.
- Dexter command coverage includes: DexLabel, DexUnreachable.
