# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/sanitizer_coverage_allowlist_ignorelist.cpp

## Purpose
exercises sanitizer coverage instrumentation behavior for `allowlist_ignorelist`; lit directives include RUN, XFAIL, REQUIRES. Source comments indicate: Tests -fsanitize-coverage-allowlist=allowlist.txt and -fsanitize-coverage-ignorelist=ignorelist.txt with libFuzzer-like coverage options.

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_cov_trace_pc_indir`, `__sanitizer_cov_trace_cmp4`. Local functions/classes: `foo(int *a, int *b)`, `bar(void (*f)())`.

## Control Flow
Defined entry/helper units include `foo(int *a, int *b)`, `bar(void (*f)())`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 123 lines, 12223 bytes. Directive mix: 1 `REQUIRES`, 1 `UNSUPPORTED`, 2 `XFAIL`, 59 `RUN`. Representative lines: `REQUIRES: has_sancovcc,stable-runtime`; `UNSUPPORTED: darwin`; `XFAIL: ubsan,tsan`; `XFAIL: android && asan`; `RUN: rm -rf %t_workdir`; `RUN: mkdir -p %t_workdir`; `RUN: cd %t_workdir`; `RUN: echo -e "src:*\nfun:*"     > al_all.txt`.
