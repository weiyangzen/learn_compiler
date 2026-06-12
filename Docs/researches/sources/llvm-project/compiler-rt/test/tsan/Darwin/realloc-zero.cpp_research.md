# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/realloc-zero.cpp

## Purpose
tests ThreadSanitizer behavior for `realloc-zero`; lit directives include RUN, CHECK. Source comments indicate: Test that realloc(nullptr, 0) return a non-NULL pointer..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `malloc`, `realloc`. Local functions/classes: `main()`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<malloc/malloc.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/mman.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 20 lines, 349 bytes. Directive mix: 2 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Okay.`.
