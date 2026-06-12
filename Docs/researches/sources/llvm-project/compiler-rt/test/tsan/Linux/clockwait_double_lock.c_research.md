# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/clockwait_double_lock.c

## Purpose
tests ThreadSanitizer behavior for `clockwait_double_lock`; lit directives include RUN, REQUIRES. Source comments indicate: Regression test for https://github.com/google/sanitizers/issues/1259.

## Important APIs/Data Structures
Targeted APIs/symbols: `pthread_create`, `pthread_join`, `pthread_mutex_lock`, `pthread_mutex_unlock`. Local functions/classes: `main()`. Data structures/globals detected: `timespec`. Macros/constants: `_GNU_SOURCE`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, signal handler installation.

## Dependencies
direct includes/imports: `<pthread.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Linux system interfaces; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior.

## Test/Build Signals
Source size: 32 lines, 674 bytes. Directive mix: 1 `RUN`, 1 `REQUIRES`. Representative lines: `RUN: %clang_tsan -O1 %s -o %t && %run %t`; `REQUIRES: glibc-2.30 || android-30`.
