# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/sanitizer_coverage_stack_depth.cpp

## Purpose
exercises sanitizer coverage instrumentation behavior for `stack_depth`; lit directives include RUN, CHECK. Source comments indicate: Tests -fsanitize-coverage=stack-depth.

## Important APIs/Data Structures
Targeted APIs/symbols: `printf`. Local functions/classes: `foo(int recurse)`, `main()`.

## Control Flow
Defined entry/helper units include `foo(int recurse)`, `main()`. Control flow notable for FileCheck validation, assertion-based validation.

## Dependencies
direct includes/imports: `<cstdint>`, `<cstdio>`, `<cassert>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 30 lines, 784 bytes. Directive mix: 5 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx -O0 -std=c++11 -fsanitize-coverage=stack-depth %s -o %t`; `RUN: %run %t 2>&1 | FileCheck %s --implicit-check-not Assertion{{.*}}failed`; `RUN: %clangxx -O0 -std=c++11 -fsanitize-coverage=trace-pc-guard,stack-depth \`; `RUN: %s -o %t`; `RUN: %run %t 2>&1 | FileCheck %s --implicit-check-not Assertion{{.*}}failed`; `CHECK: Success!`.
