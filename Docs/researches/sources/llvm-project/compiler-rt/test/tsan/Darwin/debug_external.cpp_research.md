# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/debug_external.cpp

## Purpose
tests ThreadSanitizer behavior for `debug_external`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `malloc`, `pthread_create`, `pthread_join`, `__tsan_on_report`, `__tsan_get_report_loc`, `__tsan_get_report_loc_object_type`, `__tsan_external_register_tag`, `__tsan_external_assign_tag`. Local functions/classes: `main()`, `__tsan_on_report(void *report)`. Data structures/globals detected: `size`.

## Control Flow
Defined entry/helper units include `main()`, `__tsan_on_report(void *report)`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
direct includes/imports: `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `"../test.h"`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 70 lines, 1997 bytes. Directive mix: 2 `RUN`, 5 `CHECK`. Representative lines: `RUN: %clangxx_tsan -O1 %s -o %t`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: obj = [[ADDR:0x[0-9a-f]+]]`; `CHECK: type = heap, start = [[ADDR]], size = 8`; `CHECK: object_type = MyObject`; `CHECK: Done.`; `CHECK: ThreadSanitizer: reported 1 warnings`.
