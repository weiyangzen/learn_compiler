# Research: sources/llvm-project/compiler-rt/test/scudo/mismatch.cpp

## Purpose
tests Scudo allocator behavior for `mismatch`; lit directives include RUN, CHECK. Source comments indicate: Tests that type mismatches between allocation and deallocation functions are caught when the related option is set..

## Important APIs/Data Structures
Targeted APIs/symbols: `delete`, `free`, `malloc`, `new`, `realloc`. Local functions/classes: `main(int argc, char **argv)`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<stdlib.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 30 lines, 1042 bytes. Directive mix: 5 `RUN`, 2 `CHECK`. Representative lines: `RUN: %clangxx_scudo %s -o %t`; `RUN: %env_scudo_opts=DeallocationTypeMismatch=1 not %run %t mallocdel 2>&1 | FileCheck --check-prefix=CHECK-dealloc %s`; `RUN: %env_scudo_opts=DeallocationTypeMismatch=0     %run %t mallocdel 2>&1`; `RUN: %env_scudo_opts=DeallocationTypeMismatch=1 not %run %t newfree   2>&1 | FileCheck --check-prefix=CHECK-dealloc %s`; `RUN: %env_scudo_opts=DeallocationTypeMismatch=0     %run %t newfree   2>&1`; `CHECK: -dealloc: ERROR: allocation type mismatch when deallocating address`; `CHECK: -realloc: ERROR: allocation type mismatch when reallocating address`.
