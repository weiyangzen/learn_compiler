# Research: sources/llvm-project/compiler-rt/test/shadowcallstack/overflow.c

## Purpose
tests ShadowCallStack behavior for `overflow`; lit directives include RUN, CHECK-NOT. Source comments indicate: Test that a stack overflow fails as expected On aarch64 we just load the return address from the shadow call stack so we do not expect to see the output from print_and_exit..

## Important APIs/Data Structures
Local functions/classes: `print_and_exit(void)`, `scs_main(void)`. Data structures/globals detected: `i`. Primary headers/imports shape the API surface: `<stdio.h>`, `<stdlib.h>`, `"minimal_runtime.h"`.

## Control Flow
Defined entry/helper units include `print_and_exit(void)`, `scs_main(void)`. Control flow notable for looped exercising.

## Dependencies
direct includes/imports: `<stdio.h>`, `<stdlib.h>`, `"minimal_runtime.h"`; LLVM lit substitutions/FileCheck drive compilation and execution; ShadowCallStack compiler/runtime support.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 37 lines, 946 bytes. Directive mix: 8 `RUN`, 1 `CHECK-NOT`. Representative lines: `RUN: %clang_noscs %s -o %t -DITERATIONS=3`; `RUN: %run %t | FileCheck %s`; `RUN: %clang_noscs %s -o %t -DITERATIONS=12`; `RUN: %run %t | FileCheck -check-prefix=OVERFLOW_SUCCESS %s`; `RUN: %clang_scs %s -o %t -DITERATIONS=3`; `RUN: %run %t | FileCheck %s`; `RUN: %clang_scs %s -o %t -DITERATIONS=12`; `RUN: %run %t | FileCheck %S/overflow.c`.
