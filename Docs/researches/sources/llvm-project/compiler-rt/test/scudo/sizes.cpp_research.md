# Research: sources/llvm-project/compiler-rt/test/scudo/sizes.cpp

## Purpose
tests Scudo allocator behavior for `sizes`; lit directives include RUN, CHECK. Source comments indicate: Tests for various edge cases related to sizes, notably the maximum size the allocator can allocate. Tests that an integer overflow in the parameters of calloc is caught..

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_get_allocated_size`, `calloc`, `free`, `malloc`, `new`, `realloc`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `kMaxAllowedMallocSize`, `kChunkHeaderSize`, `size`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<malloc.h>`, `<stdlib.h>`, `<string.h>`, `<limits>`, `<new>`, `<sanitizer/allocator_interface.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 75 lines, 2859 bytes. Directive mix: 10 `RUN`, 3 `CHECK`. Representative lines: `RUN: %clangxx_scudo %s -lstdc++ -o %t`; `RUN: %env_scudo_opts=allocator_may_return_null=0 not %run %t malloc 2>&1      | FileCheck %s --check-prefix=CHECK-max`; `RUN: %env_scudo_opts=allocator_may_return_null=1     %run %t malloc 2>&1`; `RUN: %env_scudo_opts=allocator_may_return_null=0 not %run %t calloc 2>&1      | FileCheck %s --check-prefix=CHECK-calloc`; `RUN: %env_scudo_opts=allocator_may_return_null=1     %run %t calloc 2>&1`; `RUN: %env_scudo_opts=allocator_may_return_null=0 not %run %t new 2>&1         | FileCheck %s --check-prefix=CHECK-max`; `RUN: %env_scudo_opts=allocator_may_return_null=1 not %run %t new 2>&1         | FileCheck %s --check-prefix=CHECK-oom`; `RUN: %env_scudo_opts=allocator_may_return_null=0 not %run %t new-nothrow 2>&1 | FileCheck %s --check-prefix=CHECK-max`.
