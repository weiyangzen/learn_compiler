# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/sanitizer_coverage_symbolize.cpp

## Purpose
exercises sanitizer coverage instrumentation behavior for `symbolize`; lit directives include RUN, CHECK, REQUIRES. Source comments indicate: Tests trace pc guard coverage collection. / In glibc 2.39+, fprintf has a nonnull attribute. Disable nonnull-attribute, / which would increase counters for ubsan..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`. Local functions/classes: `foo()`, `main()`.

## Control Flow
Defined entry/helper units include `foo()`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence; locale/libc formatting differences.

## Test/Build Signals
Source size: 29 lines, 716 bytes. Directive mix: 1 `REQUIRES`, 1 `XFAIL`, 6 `RUN`, 2 `CHECK`. Representative lines: `REQUIRES: x86_64-linux`; `XFAIL: tsan`; `RUN: rm -rf %t_workdir`; `RUN: mkdir -p %t_workdir`; `RUN: cd %t_workdir`; `RUN: %clangxx -O0 -fsanitize-coverage=trace-pc-guard -fno-sanitize=nonnull-attribute %s -o %t`; `RUN: %env_tool_opts=coverage=1 %t 2>&1 | FileCheck %s`; `RUN: rm -rf %t_workdir`.
