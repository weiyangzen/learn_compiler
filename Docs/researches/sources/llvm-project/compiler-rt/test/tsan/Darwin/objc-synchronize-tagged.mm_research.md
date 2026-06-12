# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/objc-synchronize-tagged.mm

## Purpose
tests ThreadSanitizer behavior for `objc-synchronize-tagged`; lit directives include RUN, CHECK, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_async`, `dispatch_group_create`, `dispatch_group_wait`, `dispatch_queue_create`. Local functions/classes: `main()`, `objc start`, `objc value`, `objc dealloc`. Data structures/globals detected: `field`, `value`, `i`, `j`, `x`.

## Control Flow
Defined entry/helper units include `main()`, `objc start`, `objc value`, `objc dealloc`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation, assertion-based validation, looped exercising, Objective-C autorelease scope.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 62 lines, 1350 bytes. Directive mix: 2 `RUN`, 1 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation -fobjc-arc`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world`; `CHECK-NOT: WARNING: ThreadSanitizer`.
