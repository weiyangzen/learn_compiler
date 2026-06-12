# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/sanitizer_coverage_trace_pc_guard-dso.cpp

## Purpose
exercises sanitizer coverage instrumentation behavior for `trace_pc_guard-dso`; lit directives include RUN, CHECK-NEXT, CHECK-DAG. Source comments indicate: Tests trace pc guard coverage collection. Doesn't work on big-endian targets..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `__sanitizer_cov`. Local functions/classes: `foo()`, `main()`, `bar()`, `baz()`.

## Control Flow
Defined entry/helper units include `foo()`, `main()`, `bar()`, `baz()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 73 lines, 2021 bytes. Directive mix: 1 `REQUIRES`, 1 `UNSUPPORTED`, 2 `XFAIL`, 11 `RUN`, 1 `CHECK`, 3 `CHECK-NEXT`, 3 `CHECK-DAG`, 2 `CHECK-SANCOV`, 2 `CHECK-SANCOV-NEXT`. Representative lines: `REQUIRES: has_sancovcc`; `UNSUPPORTED: ubsan,target={{(powerpc64|s390x|sparc|thumb).*}}`; `XFAIL: tsan,darwin`; `XFAIL: android && asan`; `RUN: rm -rf %t_workdir`; `RUN: mkdir -p %t_workdir`; `RUN: cd %t_workdir`; `RUN: %clangxx -DSHARED1 -O0 -fsanitize-coverage=trace-pc-guard -shared %s -o %t_1.so -fPIC`.
