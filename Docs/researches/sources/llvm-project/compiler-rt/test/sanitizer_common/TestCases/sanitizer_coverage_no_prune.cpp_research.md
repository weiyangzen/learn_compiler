# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/sanitizer_coverage_no_prune.cpp

## Purpose
exercises sanitizer coverage instrumentation behavior for `no_prune`; lit directives include RUN, XFAIL, REQUIRES. Source comments indicate: Tests -fsanitize-coverage=no-prune.

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_cov_trace_pc`. Local functions/classes: `foo(int *a)`.

## Control Flow
Defined entry/helper units include `foo(int *a)`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 16 lines, 770 bytes. Directive mix: 1 `REQUIRES`, 1 `UNSUPPORTED`, 2 `XFAIL`, 4 `RUN`. Representative lines: `REQUIRES: has_sancovcc,stable-runtime`; `UNSUPPORTED: i386-darwin`; `XFAIL: ubsan`; `XFAIL: android && asan`; `RUN: %clangxx -O0 %s -S -o - -emit-llvm -fsanitize-coverage=trace-pc,bb,no-prune 2>&1 | grep "call void @__sanitizer_cov_trace_pc" | count 3`; `RUN: %clangxx -O0 %s -S -o - -emit-llvm -fsanitize-coverage=trace-pc,bb          2>&1 | grep "call void @__sanitizer_cov_trace_pc" | count 2`; `RUN: %clangxx -O0 %s -S -o - -emit-llvm -fsanitize-coverage=trace-pc,no-prune    2>&1 | grep "call void @__sanitizer_cov_trace_pc" | count 4`; `RUN: %clangxx -O0 %s -S -o - -emit-llvm -fsanitize-coverage=trace-pc             2>&1 | grep "call void @__sanitizer_cov_trace_pc" | count 3`.
