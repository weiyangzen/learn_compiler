# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/xpc.mm

## Purpose
tests ThreadSanitizer behavior for `xpc`; lit directives include RUN, UNSUPPORTED, CHECK.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_queue_create`, `dispatch_sync`. Local functions/classes: `main(int argc, const char *argv[])`. Data structures/globals detected: `global`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation, Objective-C autorelease scope.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 76 lines, 2345 bytes. Directive mix: 2 `RUN`, 1 `UNSUPPORTED`, 1 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %run %t 2>&1 | FileCheck %s`; `UNSUPPORTED: ios`; `CHECK: Done.`; `CHECK-NOT: WARNING: ThreadSanitizer`.
