# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/malloc-stack-logging.cpp

## Purpose
tests ThreadSanitizer behavior for `malloc-stack-logging`; lit directives include RUN, CHECK. Source comments indicate: Test that MallocStackLogging=1 doesn't crash. MallocStackLogging turns on callbacks from mmap/munmap libc function into libmalloc. Darwin-specific ThreadState initialization needs to avoid calling the library functions (and.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `mmap`, `munmap`, `pthread_create`, `pthread_join`. Local functions/classes: `main()`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
direct includes/imports: `<pthread.h>`, `<stdlib.h>`, `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 24 lines, 668 bytes. Directive mix: 2 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_tsan -O1 %s -o %t`; `RUN: env MallocStackLogging=1 %run %t 2>&1 | FileCheck %s`; `CHECK: Done.`.
