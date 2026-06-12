# Research: sources/llvm-project/compiler-rt/test/metadata/uar.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/metadata/uar.cpp` is a regression test that exercises compiler-rt sanitizer coverage metadata instrumentation. The file focuses on `uar.cpp` / uar, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `escape`, `use`, `empty`, `simple`, `builtins`, `ellipsis`, `non_empty_function`, `no_stack_args`, `stack_args`, `more_stack_args`, `struct_stack_args`, `tail_called`, `with_tail_call`, `noreturn`, `with_noreturn_tail_call`, `local_array`, `and 2 more`.

Data structures/classes declared locally: `large`.

Notable globals or test data: `sink`, `x`, `data`.

Headers show dependencies on `common.h`.

Preprocessor feature switches/macros include `FUNCTIONS`.

## Control Flow

The file provides helper functions, callbacks, or declarations that are driven by the test harness or another entry point in the same translation unit. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `common.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with sanitizer metadata-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to sanitizer coverage metadata callbacks and instrumentation emitted by the compiler.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx %s -O1 -o %t -fexperimental-sanitize-metadata=covered,uar && %t | FileCheck %s; RUN: %clangxx %s -O1 -o %t -fexperimental-sanitize-metadata=covered,uar -fsanitize=address,signed-integer-overflow,alignment && %t | FileCheck %s; RUN: %clangxx %s -O1 -o %t -mcmodel=large -fexperimental-sanitize-metadata=covered,uar -fsanitize=address,signed-integer-overflow,alignment && %t | FileCheck %s.

FileCheck/diagnostic anchors include 15 annotated expectation line(s), covering prefixes or messages such as: CHECK-DAG: metadata add version 2; CHECK-DAG: empty: features=0 stack_args=0; CHECK-DAG: simple: features=0 stack_args=0; CHECK-DAG: builtins: features=0 stack_args=0; CHECK-DAG: ellipsis: features=0 stack_args=0; ... .

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `FileCheck`.
