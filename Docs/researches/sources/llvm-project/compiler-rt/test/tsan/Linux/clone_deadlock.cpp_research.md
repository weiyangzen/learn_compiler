# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/clone_deadlock.cpp

## Purpose
tests ThreadSanitizer behavior for `clone_deadlock`; lit directives include RUN, CHECK.

## Important APIs/Data Structures
Targeted APIs/symbols: `clone`, `fprintf`, `pthread_create`. Local functions/classes: `cloned(void *arg)`, `main()`. Data structures/globals detected: `counter`, `i`, `stack`, `pid`.

## Control Flow
Defined entry/helper units include `cloned(void *arg)`, `main()`. Control flow notable for thread creation, clone-based thread/process creation, FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `"../test.h"`, `<errno.h>`, `<sched.h>`, `<sys/types.h>`, `<sys/wait.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Linux system interfaces; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 40 lines, 887 bytes. Directive mix: 1 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_tsan -O1 %s -o %t && %env_tsan_opts=atexit_sleep_ms=0 %run %t 2>&1 | FileCheck %s`; `CHECK: DONE`.
