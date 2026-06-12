# Research: sources/llvm-project/compiler-rt/test/metadata/covered.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/metadata/covered.cpp` is a regression test that exercises compiler-rt sanitizer coverage metadata instrumentation. The file focuses on `covered.cpp` / covered, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `escape`, `empty`, `normal`, `with_const_global`, `with_atomic`, `with_atomic_escape`, `with_atomic_escape_lots_of_args`, `ellipsis`, `ellipsis_with_atomic`.

Notable globals or test data: `const_global`, `x`.

Headers show dependencies on `common.h`.

Preprocessor feature switches/macros include `FUNCTIONS`.

## Control Flow

The file provides helper functions, callbacks, or declarations that are driven by the test harness or another entry point in the same translation unit. The lit flow has 9 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `common.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with sanitizer metadata-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to sanitizer coverage metadata callbacks and instrumentation emitted by the compiler.

## Risks

OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx %s -o %t && %t | FileCheck %s; RUN: %clangxx %s -o %t -fexperimental-sanitize-metadata=covered && %t | FileCheck -check-prefix=CHECK-C %s; RUN: %clangxx %s -o %t -fexperimental-sanitize-metadata=atomics && %t | FileCheck -check-prefix=CHECK-A %s; ... (9 total).

FileCheck/diagnostic anchors include 59 annotated expectation line(s), covering prefixes or messages such as: CHECK-NOT: metadata add; CHECK: main; CHECK-NOT: metadata del; CHECK-C:      empty: features=0; CHECK-A-NOT:  empty:; ... .

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `FileCheck`.
