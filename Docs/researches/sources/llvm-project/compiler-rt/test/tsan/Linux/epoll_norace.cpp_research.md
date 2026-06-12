# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/epoll_norace.cpp

## Purpose
tests ThreadSanitizer behavior for `epoll_norace`; lit directives include RUN, CHECK. Source comments indicate: The test captures what some high-performance networking servers do. One thread writes to an fd, and another just receives an epoll notification about the write to synchronize with the first thread.

## Important APIs/Data Structures
Targeted APIs/symbols: `close`, `fprintf`, `printf`, `pthread_create`, `pthread_join`, `write`. Local functions/classes: `main()`. Data structures/globals detected: `epoll_event`, `efd`, `fd`, `to_add`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
direct includes/imports: `"../test.h"`, `<errno.h>`, `<sys/epoll.h>`, `<sys/eventfd.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Linux system interfaces; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 42 lines, 1293 bytes. Directive mix: 1 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`; `CHECK: DONE`.
