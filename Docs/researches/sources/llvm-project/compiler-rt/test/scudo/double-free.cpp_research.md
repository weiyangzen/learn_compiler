# Research: sources/llvm-project/compiler-rt/test/scudo/double-free.cpp

## Purpose
tests Scudo allocator behavior for `double-free`; lit directives include RUN, CHECK. Source comments indicate: Tests double-free error on pointers allocated with different allocation functions..

## Important APIs/Data Structures
Targeted APIs/symbols: `delete`, `free`, `malloc`, `new`. Local functions/classes: `main(int argc, char **argv)`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for FileCheck validation, assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<stdlib.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 36 lines, 770 bytes. Directive mix: 4 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_scudo %s -o %t`; `RUN: not %run %t malloc   2>&1 | FileCheck %s`; `RUN: not %run %t new      2>&1 | FileCheck %s`; `RUN: not %run %t newarray 2>&1 | FileCheck %s`; `CHECK: ERROR: invalid chunk state`.
