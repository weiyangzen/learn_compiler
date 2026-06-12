# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/fork_deadlock.cpp

## Purpose
tests ThreadSanitizer behavior for `fork_deadlock`; lit directives include CHECK, UNSUPPORTED, RUN. Source comments indicate: TODO(#96597): fix and reenable This test models what happens on Mac when fork calls malloc/free inside of our atfork callbacks..

## Important APIs/Data Structures
Targeted APIs/symbols: `fork`, `fprintf`, `free`, `malloc`, `pthread_create`, `write`, `__tsan_test_only_on_fork`. Local functions/classes: `main()`. Data structures/globals detected: `kBlocks`, `i`, `pid`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, process forking, FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `"../test.h"`, `"syscall.h"`, `<errno.h>`, `<string.h>`, `<sys/types.h>`, `<sys/wait.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 69 lines, 1785 bytes. Directive mix: 1 `UNSUPPORTED`, 1 `RUN`, 2 `CHECK`. Representative lines: `UNSUPPORTED: darwin`; `RUN: %clangxx_tsan -O1 %s -o %t && %env_tsan_opts=atexit_sleep_ms=0 %run %t 2>&1 | FileCheck %s`; `CHECK: __tsan_test_only_on_fork`; `CHECK: DONE`.
