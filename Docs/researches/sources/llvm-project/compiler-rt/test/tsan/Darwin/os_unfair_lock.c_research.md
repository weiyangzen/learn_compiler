# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/os_unfair_lock.c

## Purpose
tests ThreadSanitizer behavior for `os_unfair_lock`; lit directives include RUN, CHECK.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `new`, `pthread_create`, `pthread_join`. Local functions/classes: `main()`. Data structures/globals detected: `global_variable`, `flags_available`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
direct includes/imports: `<Availability.h>`, `<os/lock.h>`, `<pthread.h>`, `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 60 lines, 1648 bytes. Directive mix: 2 `RUN`, 2 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t`; `RUN: %run %t 2>&1 | FileCheck %s --implicit-check-not='ThreadSanitizer'`; `CHECK: global_variable = 2`; `CHECK: global_variable = 4`.
