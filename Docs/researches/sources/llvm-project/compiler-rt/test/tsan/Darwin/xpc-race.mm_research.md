# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/xpc-race.mm

## Purpose
tests ThreadSanitizer behavior for `xpc-race`; lit directives include CHECK, RUN, UNSUPPORTED.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_queue_create`, `dispatch_sync`, `fprintf`, `write`. Local functions/classes: `main(int argc, const char *argv[])`. Data structures/globals detected: `global`, `msg_number`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation, looped exercising, Objective-C autorelease scope.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 92 lines, 2766 bytes. Directive mix: 2 `RUN`, 1 `UNSUPPORTED`, 8 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `UNSUPPORTED: ios`; `CHECK: Hello world.`; `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK: Write of size 8`; `CHECK: #0 {{.*}}xpc-race.mm:[[@LINE-3]]`; `CHECK: Previous write of size 8`.
