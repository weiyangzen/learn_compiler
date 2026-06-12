# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/workerthreads.mm

## Purpose
tests ThreadSanitizer behavior for `workerthreads`; lit directives include CHECK, RUN, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_async`, `dispatch_sync`, `fprintf`, `write`. Local functions/classes: `main()`. Data structures/globals detected: `global`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 43 lines, 1075 bytes. Directive mix: 2 `RUN`, 8 `CHECK`, 2 `CHECK-NOT`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK: Write of size 8`; `CHECK: Previous write of size 8`; `CHECK: Location is global`; `CHECK: Thread {{.*}} is a GCD worker thread`.
