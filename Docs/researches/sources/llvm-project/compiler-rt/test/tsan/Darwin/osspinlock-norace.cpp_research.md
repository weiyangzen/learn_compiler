# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/osspinlock-norace.cpp

## Purpose
tests ThreadSanitizer behavior for `osspinlock-norace`; lit directives include CHECK, RUN, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `pthread_create`, `pthread_join`. Local functions/classes: `main()`. Data structures/globals detected: `Global`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
direct includes/imports: `<pthread.h>`, `<stdint.h>`, `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 34 lines, 713 bytes. Directive mix: 1 `RUN`, 2 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: Done.`; `CHECK-NOT: WARNING: ThreadSanitizer`.
