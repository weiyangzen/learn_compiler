# Research: sources/llvm-project/compiler-rt/test/scudo/aligned-new.cpp

## Purpose
tests Scudo allocator behavior for `aligned-new`; lit directives include RUN, CHECK. Source comments indicate: Tests that the C++17 aligned new/delete operators are working as expected. Currently we do not check the consistency of the alignment on deallocation, so this just tests that the APIs work..

## Important APIs/Data Structures
Targeted APIs/symbols: `delete`, `new`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `nothrow_t`, `class`, `S12`, `alignas`, `a`, `alignment`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for FileCheck validation, assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<stdint.h>`, `<stdio.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 99 lines, 3344 bytes. Directive mix: 4 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_scudo %s -o %t`; `RUN: %run %t valid   2>&1`; `RUN: %env_scudo_opts=allocator_may_return_null=1     %run %t invalid 2>&1`; `RUN: %env_scudo_opts=allocator_may_return_null=0 not %run %t invalid 2>&1 | FileCheck %s`; `CHECK: Scudo ERROR: invalid allocation alignment`.
