# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/xpc-cancel.mm

## Purpose
tests ThreadSanitizer behavior for `xpc-cancel`; lit directives include RUN, CHECK, UNSUPPORTED.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_async`, `dispatch_queue_create`, `fprintf`. Local functions/classes: `main(int argc, const char *argv[])`. Data structures/globals detected: `global`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 39 lines, 970 bytes. Directive mix: 2 `RUN`, 1 `UNSUPPORTED`, 2 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %run %t 2>&1 | FileCheck %s`; `UNSUPPORTED: ios`; `CHECK: Hello world.`; `CHECK-NOT: WARNING: ThreadSanitizer`; `CHECK: Done.`.
