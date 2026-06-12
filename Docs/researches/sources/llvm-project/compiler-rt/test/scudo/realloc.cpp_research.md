# Research: sources/llvm-project/compiler-rt/test/scudo/realloc.cpp

## Purpose
tests Scudo allocator behavior for `realloc`; lit directives include RUN, CHECK. Source comments indicate: Tests that our reallocation function returns the same pointer when the requested size can fit into the previously allocated chunk. Also tests that a new chunk is returned if the size is greater, and that the contents of the.

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_get_allocated_size`, `free`, `malloc`, `new`, `realloc`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `size`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for FileCheck validation, assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<assert.h>`, `<malloc.h>`, `<string.h>`, `<vector>`, `<sanitizer/allocator_interface.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 92 lines, 3194 bytes. Directive mix: 4 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_scudo %s -lstdc++ -o %t`; `RUN: %run %t pointers   2>&1`; `RUN: %run %t contents   2>&1`; `RUN: %run %t usablesize 2>&1`; `CHECK: ERROR: invalid chunk type when reallocating address`.
