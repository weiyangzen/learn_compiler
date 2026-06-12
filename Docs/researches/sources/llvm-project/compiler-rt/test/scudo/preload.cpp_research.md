# Research: sources/llvm-project/compiler-rt/test/scudo/preload.cpp

## Purpose
tests Scudo allocator behavior for `preload`; lit directives include RUN, REQUIRES, CHECK. Source comments indicate: Test that the preloaded runtime works without linking the static library. This way of setting LD_PRELOAD does not work with Android test runner..

## Important APIs/Data Structures
Targeted APIs/symbols: `delete`, `new`. Local functions/classes: `main(int argc, char *argv[])`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for FileCheck validation, assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 21 lines, 534 bytes. Directive mix: 3 `RUN`, 1 `REQUIRES`, 1 `CHECK`. Representative lines: `RUN: %clang %s -lstdc++ -o %t`; `RUN: env LD_PRELOAD=%shared_libscudo    not %run %t 2>&1 | FileCheck %s`; `RUN: env LD_PRELOAD=%shared_minlibscudo not %run %t 2>&1 | FileCheck %s`; `REQUIRES: !android`; `CHECK: ERROR: invalid chunk state`.
