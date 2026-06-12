# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/subtools/test/target_run_args_with_command.c

## Purpose
Dexter subtool test fixture for parser, diagnostic, address, or run-argument behavior. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- Dexter command APIs exercised: DexLabel, DexUnreachable, DexCommandLine, DexExpectWatchValue.
- test directives: UNSUPPORTED: system-windows; RUN: %dexter_regression_test_c_build %s -o %t; RUN: %dexter_regression_test_run --binary %t --target-run-args "a b 'c d'" -- %s | FileCheck %s; CHECK: target_run_args_with_command.c:.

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
- Debug value rendering can vary by compiler optimization, target ABI, and debugger version.

## Test/Build Signals
- Embedded test signals: UNSUPPORTED: system-windows; RUN: %dexter_regression_test_c_build %s -o %t; RUN: %dexter_regression_test_run --binary %t --target-run-args "a b 'c d'" -- %s | FileCheck %s; CHECK: target_run_args_with_command.c:.
- Dexter command coverage includes: DexLabel, DexUnreachable, DexCommandLine, DexExpectWatchValue.
