# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/dlsym_alloc.c

## Purpose
checks sanitizer common runtime behavior for `dlsym_alloc`; lit directives include RUN, UNSUPPORTED. Source comments indicate: FIXME: investigate why this fails on macos.

## Important APIs/Data Structures
Targeted APIs/symbols: `calloc`, `free`, `malloc`, `realloc`, `__tsan_default_options`. Local functions/classes: `main(int argc, char **argv)`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
direct includes/imports: `<stdlib.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 58 lines, 1402 bytes. Directive mix: 1 `RUN`, 1 `UNSUPPORTED`. Representative lines: `RUN: %clang -O0 %s -o %t && %run %t`; `UNSUPPORTED: darwin`.
