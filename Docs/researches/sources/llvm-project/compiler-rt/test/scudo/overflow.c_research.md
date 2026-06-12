# Research: sources/llvm-project/compiler-rt/test/scudo/overflow.c

## Purpose
tests Scudo allocator behavior for `overflow`; lit directives include RUN, CHECK. Source comments indicate: Tests that header corruption of an allocated or quarantined chunk is caught..

## Important APIs/Data Structures
Targeted APIs/symbols: `free`, `malloc`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for FileCheck validation, assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<assert.h>`, `<stdlib.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 38 lines, 1043 bytes. Directive mix: 3 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clang_scudo %s -o %t`; `RUN: not %run %t malloc     2>&1 | FileCheck %s`; `RUN: %env_scudo_opts=QuarantineSizeKb=64 not %run %t quarantine 2>&1 | FileCheck %s`; `CHECK: ERROR: corrupted chunk header at address`.
