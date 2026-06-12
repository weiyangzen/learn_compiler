# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/printf-ldbl.c

## Purpose
checks sanitizer common runtime behavior for `printf-ldbl`; lit directives include RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `snprintf`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `buf`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<stdio.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 13 lines, 277 bytes. Directive mix: 1 `RUN`. Representative lines: `RUN: %clang %s -o %t && %run %t 2>&1`.
