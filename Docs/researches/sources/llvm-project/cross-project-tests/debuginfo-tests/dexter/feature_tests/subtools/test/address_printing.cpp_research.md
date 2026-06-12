# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/subtools/test/address_printing.cpp

## Purpose
Dexter subtool test fixture for parser, diagnostic, address, or run-argument behavior. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- Dexter command APIs exercised: DexLabel, DexDeclareAddress, DexExpectWatchValue.
- test directives: UNSUPPORTED: system-windows; RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: not %dexter_regression_test_run --binary %t -v -- %s | FileCheck %s; CHECK: Resolved Addresses:; CHECK: Unresolved Addresses:; plus 4 more.

## Control Flow
- Runtime control starts in the detected function bodies, usually main or a small helper called by main, to create a predictable debug trace.
- Dexter scans comments for command invocations, sets breakpoints/watch expectations, and compares them with debugger observations.
- lit consumes RUN/REQUIRES/XFAIL-style directives before invoking the compiler, debugger, or FileCheck pipeline.
- DexLimitSteps narrows the stepping region before value or line expectations are evaluated.

## Dependencies
- depends on lit substitution variables and debugger/compiler tools referenced by RUN lines
- depends on Dexter command parsing and debugger-state comparison logic

## Integration Points
- Integrated through Dexter feature-test discovery and LLVM lit execution.

## Risks
- Debug value rendering can vary by compiler optimization, target ABI, and debugger version.
- Stepping behavior can shift with debug-info quality, inlining, and line-table changes.

## Test/Build Signals
- Embedded test signals: UNSUPPORTED: system-windows; RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: not %dexter_regression_test_run --binary %t -v -- %s | FileCheck %s; CHECK: Resolved Addresses:; CHECK: Unresolved Addresses:; CHECK: expected encountered watches:; plus 3 more directives.
- Dexter command coverage includes: DexLabel, DexDeclareAddress, DexExpectWatchValue.
