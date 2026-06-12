# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/feature_tests/subtools/test/err_limit_steps_no_values.cpp

## Purpose
Dexter subtool test fixture for parser, diagnostic, address, or run-argument behavior. Embedded directives define expected execution under lit or debugger harnesses.

## Important APIs/Data Structures
- Dexter command APIs exercised: DexLimitSteps.
- test directives: RUN: not %dexter_base test --binary %s %dexter_regression_test_debugger_args -- %s | FileCheck %s; CHECK: parser error:{{.*}}err_limit_steps_no_values.cpp(9): expected 0 or at least 2 positional arguments.

## Control Flow
- Dexter scans comments for command invocations, sets breakpoints/watch expectations, and compares them with debugger observations.
- lit consumes RUN/REQUIRES/XFAIL-style directives before invoking the compiler, debugger, or FileCheck pipeline.
- DexLimitSteps narrows the stepping region before value or line expectations are evaluated.

## Dependencies
- depends on lit substitution variables and debugger/compiler tools referenced by RUN lines
- depends on Dexter command parsing and debugger-state comparison logic

## Integration Points
- Integrated through Dexter feature-test discovery and LLVM lit execution.

## Risks
- Expected-failure diagnostics are brittle if parser wording, line numbers, or scoring changes.
- Stepping behavior can shift with debug-info quality, inlining, and line-table changes.

## Test/Build Signals
- Embedded test signals: RUN: not %dexter_base test --binary %s %dexter_regression_test_debugger_args -- %s | FileCheck %s; CHECK: parser error:{{.*}}err_limit_steps_no_values.cpp(9): expected 0 or at least 2 positional arguments.
- Dexter command coverage includes: DexLimitSteps.
