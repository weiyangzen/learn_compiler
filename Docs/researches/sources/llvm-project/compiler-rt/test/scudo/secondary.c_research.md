# Research: sources/llvm-project/compiler-rt/test/scudo/secondary.c

## Purpose
tests Scudo allocator behavior for `secondary`; lit directives include RUN, CHECK. Source comments indicate: Test that we hit a guard page when writing past the end of a chunk allocated by the Secondary allocator, or writing too far in front of it..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `free`, `malloc`, `sigaction`, `signal`. Local functions/classes: `handler(int signo, siginfo_t *info, void *uctx)`, `main(int argc, char **argv)`. Data structures/globals detected: `sigaction`, `page_size`, `size`, `i`.

## Control Flow
Defined entry/helper units include `handler(int signo, siginfo_t *info, void *uctx)`, `main(int argc, char **argv)`. Control flow notable for sigaction handler installation, FileCheck validation, assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<assert.h>`, `<malloc.h>`, `<signal.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 52 lines, 1388 bytes. Directive mix: 3 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clang_scudo %s -o %t`; `RUN: %run %t after  2>&1 | FileCheck %s`; `RUN: %run %t before 2>&1 | FileCheck %s`; `CHECK: SCUDO SIGSEGV`.
