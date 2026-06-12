# Research: sources/llvm-project/compiler-rt/test/scudo/fsanitize.c

## Purpose
tests Scudo allocator behavior for `fsanitize`; lit directives include RUN, CHECK. Source comments indicate: Test various -fsanitize= additional flags combinations..

## Important APIs/Data Structures
Targeted APIs/symbols: `free`, `malloc`. Local functions/classes: `main(int argc, char *argv[])`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for FileCheck validation, assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<stdlib.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 28 lines, 900 bytes. Directive mix: 10 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clang_scudo %s -o %t`; `RUN: not %run %t 2>&1 | FileCheck %s`; `RUN: %clang_scudo -shared-libsan %s -o %t`; `RUN: env LD_LIBRARY_PATH=`dirname %shared_libscudo`:$LD_LIBRARY_PATH not %run %t 2>&1 | FileCheck %s`; `RUN: %clang_scudo -shared-libsan -fsanitize-minimal-runtime %s -o %t`; `RUN: env LD_LIBRARY_PATH=`dirname %shared_minlibscudo`:$LD_LIBRARY_PATH not %run %t 2>&1 | FileCheck %s`; `RUN: %clang_scudo -static-libsan %s -o %t`; `RUN: not %run %t 2>&1 | FileCheck %s`.
