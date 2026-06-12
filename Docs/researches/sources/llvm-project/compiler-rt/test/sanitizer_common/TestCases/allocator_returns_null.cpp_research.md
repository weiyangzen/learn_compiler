# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/allocator_returns_null.cpp

## Purpose
checks sanitizer common runtime behavior for `allocator_returns_null`; lit directives include RUN, CHECK, CHECK-NULL. Source comments indicate: Test the behavior of malloc/calloc/realloc/new when the allocation size exceeds the sanitizer's allocator max allowed one. By default (allocator_may_return_null=0) the process should crash. With.

## Important APIs/Data Structures
Targeted APIs/symbols: `calloc`, `fprintf`, `free`, `malloc`, `new`, `realloc`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `kMaxAllowedMallocSizePlusOne`, `kMaxSizeT`, `kArraySize`, `kArraySize2`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<assert.h>`, `<errno.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<limits>`, `<new>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 122 lines, 5751 bytes. Directive mix: 30 `RUN`, 1 `UNSUPPORTED`, 24 `CHECK`, 2 `CHECK-NULL`. Representative lines: `RUN: %clangxx -O0 %s -o %t`; `RUN: not %run %t malloc 2>&1 | FileCheck %s --check-prefix=CHECK-mCRASH`; `RUN: %env_tool_opts=allocator_may_return_null=0 not %run %t malloc 2>&1 \`; `RUN: | FileCheck %s --check-prefix=CHECK-mCRASH`; `RUN: %env_tool_opts=allocator_may_return_null=1     %run %t malloc 2>&1 \`; `RUN: | FileCheck %s --check-prefix=CHECK-NULL`; `RUN: %env_tool_opts=allocator_may_return_null=0 not %run %t calloc 2>&1 \`; `RUN: | FileCheck %s --check-prefix=CHECK-cCRASH`.
