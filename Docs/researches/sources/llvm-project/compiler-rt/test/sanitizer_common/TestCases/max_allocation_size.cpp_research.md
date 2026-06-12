# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/max_allocation_size.cpp

## Purpose
checks sanitizer common runtime behavior for `max_allocation_size`; lit directives include RUN, CHECK, UNSUPPORTED. Source comments indicate: Test the behavior of malloc/calloc/realloc/new when the allocation size exceeds the configured max_allocation_size_mb flag. By default (allocator_may_return_null=0) the process should crash. With.

## Important APIs/Data Structures
Targeted APIs/symbols: `calloc`, `delete`, `fprintf`, `free`, `malloc`, `new`, `realloc`. Local functions/classes: `deallocate(const char *Action, void *Ptr)`, `main(int Argc, char **Argv)`. Data structures/globals detected: `MaxAllocationSize`, `pstr`, `i`.

## Control Flow
Defined entry/helper units include `deallocate(const char *Action, void *Ptr)`, `main(int Argc, char **Argv)`. Control flow notable for assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<assert.h>`, `<errno.h>`, `<limits>`, `<new>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; symbolizer path and debug-info dependence; locale/libc formatting differences.

## Test/Build Signals
Source size: 153 lines, 6627 bytes. Directive mix: 35 `RUN`, 2 `UNSUPPORTED`, 24 `CHECK`, 2 `CHECK-NULL`, 1 `CHECK-NOTNULL-NOT`. Representative lines: `RUN: %clangxx -O0 %s -o %t`; `RUN: %run %t malloc 2>&1 | FileCheck %s --check-prefix=CHECK-NOTNULL`; `RUN: %env_tool_opts=max_allocation_size_mb=3 %run %t malloc 2>&1 \`; `RUN: | FileCheck %s --check-prefix=CHECK-NOTNULL`; `RUN: %env_tool_opts=max_allocation_size_mb=2:allocator_may_return_null=0 \`; `RUN: not %run %t malloc 2>&1 | FileCheck %s --check-prefix=CHECK-mCRASH`; `RUN: %env_tool_opts=max_allocation_size_mb=2:allocator_may_return_null=1 \`; `RUN: %run %t malloc 2>&1 | FileCheck %s --check-prefix=CHECK-NULL`.
