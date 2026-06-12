# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/deadlock.mm

## Purpose
tests ThreadSanitizer behavior for `deadlock`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_async`, `dispatch_sync`, `fprintf`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`. Local functions/classes: `main(int argc, const char *argv[])`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 47 lines, 1132 bytes. Directive mix: 2 `RUN`, 3 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: WARNING: ThreadSanitizer: lock-order-inversion (potential deadlock)`; `CHECK: Done.`.
