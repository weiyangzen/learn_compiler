# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/signals-blocked.cpp

## Purpose
tests ThreadSanitizer behavior for `signals-blocked`; lit directives include CHECK-NOT, CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `pthread_create`, `pthread_join`, `sigaction`, `signal`, `usleep`. Local functions/classes: `handler(int sig)`, `thr(void *p)`, `main()`. Data structures/globals detected: `sigaction`, `signal_delivered`, `ret`.

## Control Flow
Defined entry/helper units include `handler(int sig)`, `thr(void *p)`, `main()`. Control flow notable for thread creation, sigaction handler installation, FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<signal.h>`, `<sys/types.h>`, `<sys/time.h>`, `<unistd.h>`, `<errno.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 75 lines, 1467 bytes. Directive mix: 1 `RUN`, 2 `CHECK-NOT`, 2 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t && %run %t 2>&1 | FileCheck %s`; `CHECK-NOT: WARNING: ThreadSanitizer:`; `CHECK: SIGNAL DELIVERED`; `CHECK: DONE`; `CHECK-NOT: WARNING: ThreadSanitizer:`.
