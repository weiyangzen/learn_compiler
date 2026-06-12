# Research: sources/llvm-project/compiler-rt/test/scudo/sized-delete.cpp

## Purpose
tests Scudo allocator behavior for `sized-delete`; lit directives include RUN, CHECK. Source comments indicate: Ensures that the sized delete operator errors out when the appropriate option is passed and the sizes do not match between allocation and deallocation functions..

## Important APIs/Data Structures
Targeted APIs/symbols: `delete`, `new`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `long`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for FileCheck validation, assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<stdlib.h>`, `<string.h>`, `<new>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 40 lines, 1327 bytes. Directive mix: 7 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_scudo -fsized-deallocation %s -o %t`; `RUN: %env_scudo_opts=DeleteSizeMismatch=1     %run %t gooddel    2>&1`; `RUN: %env_scudo_opts=DeleteSizeMismatch=1 not %run %t baddel     2>&1 | FileCheck %s`; `RUN: %env_scudo_opts=DeleteSizeMismatch=0     %run %t baddel     2>&1`; `RUN: %env_scudo_opts=DeleteSizeMismatch=1     %run %t gooddelarr 2>&1`; `RUN: %env_scudo_opts=DeleteSizeMismatch=1 not %run %t baddelarr  2>&1 | FileCheck %s`; `RUN: %env_scudo_opts=DeleteSizeMismatch=0     %run %t baddelarr  2>&1`; `CHECK: ERROR: invalid sized delete when deallocating address`.
