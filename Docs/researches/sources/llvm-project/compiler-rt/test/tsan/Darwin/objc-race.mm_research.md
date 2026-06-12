# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/objc-race.mm

## Purpose
tests ThreadSanitizer behavior for `objc-race`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_async`, `dispatch_sync`, `new`, `write`. Local functions/classes: `main()`, `objc method:`. Data structures/globals detected: `instance_variable`.

## Control Flow
Defined entry/helper units include `main()`, `objc method:`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 55 lines, 1186 bytes. Directive mix: 2 `RUN`, 8 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK: Write of size 8`; `CHECK: #0 -[MyClass method:]`; `CHECK: Previous write of size 8`; `CHECK: #0 -[MyClass method:]`.
