# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/reallocarray-overflow.cpp

## Purpose
checks sanitizer common runtime behavior for `reallocarray-overflow`; lit directives include RUN, REQUIRES, CHECK.

## Important APIs/Data Structures
Targeted APIs/symbols: `printf`, `reallocarray`. Local functions/classes: `main()`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 19 lines, 651 bytes. Directive mix: 3 `RUN`, 1 `REQUIRES`, 1 `CHECK`, 1 `CHECK-NULL`. Representative lines: `RUN: %clangxx  -O0 %s -o %t`; `RUN: %env_tool_opts=allocator_may_return_null=0 not %run %t 2>&1 | FileCheck %s`; `RUN: %env_tool_opts=allocator_may_return_null=1 %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-NULL`; `REQUIRES: stable-runtime && !ubsan && !darwin`; `CHECK: {{ERROR: .*Sanitizer: reallocarray parameters overflow: count \* size \(.* \* 1000\) cannot be represented in type size_t}}`; `CHECK-NULL: reallocarray returned: 0`.
