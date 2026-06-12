# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/subtools/test/err_syntax.cpp

## Purpose
Dexter subtool test fixture for parser, diagnostic, address, or run-argument behavior. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- Dexter command APIs exercised: DexExpectWatchValue.
- test directives: RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: not %dexter_base test --binary %t %dexter_regression_test_debugger_args \; RUN: -v -- %s | FileCheck %s --match-full-lines --strict-whitespace; CHECK:parser error:{{.*}}err_syntax.cpp(18): invalid syntax; CHECK:// {{Dex}}ExpectWatchValue(,'a', 3, 3, 3, 3, on_line=0); plus 1 more.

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
- Embedded test signals: RUN: %dexter_regression_test_cxx_build %s -o %t; RUN: not %dexter_base test --binary %t %dexter_regression_test_debugger_args \; RUN: -v -- %s | FileCheck %s --match-full-lines --strict-whitespace; CHECK:parser error:{{.*}}err_syntax.cpp(18): invalid syntax; CHECK:// {{Dex}}ExpectWatchValue(,'a', 3, 3, 3, 3, on_line=0); CHECK: ^.
- Dexter command coverage includes: DexExpectWatchValue.
