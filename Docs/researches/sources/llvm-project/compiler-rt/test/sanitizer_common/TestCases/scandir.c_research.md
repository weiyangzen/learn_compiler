# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/scandir.c

## Purpose
checks sanitizer common runtime behavior for `scandir`; lit directives include RUN, REQUIRES.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `free`, `scandir`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `dirent`, `count`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for looped exercising.

## Dependencies
direct includes/imports: `<dirent.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 26 lines, 618 bytes. Directive mix: 1 `REQUIRES`, 4 `RUN`. Representative lines: `REQUIRES: (linux && !android) || freebsd`; `RUN: rm -rf %t-dir`; `RUN: mkdir -p %t-dir`; `RUN: touch %t-dir/a %t-dir/b %t-dir/c`; `RUN: %clang %s -DTEMP_DIR='"'"%t-dir"'"' -o %t && %run %t 2>&1`.
