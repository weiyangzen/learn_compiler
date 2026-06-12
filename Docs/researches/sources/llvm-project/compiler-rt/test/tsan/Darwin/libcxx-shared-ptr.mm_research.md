# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/libcxx-shared-ptr.mm

## Purpose
tests ThreadSanitizer behavior for `libcxx-shared-ptr`; lit directives include RUN, CHECK, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_async`, `fprintf`, `new`. Local functions/classes: `setGlobal()`, `main(int argc, const char *argv[])`. Data structures/globals detected: `MyStruct`, `my_global`.

## Control Flow
Defined entry/helper units include `setGlobal()`, `main(int argc, const char *argv[])`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 50 lines, 956 bytes. Directive mix: 2 `RUN`, 2 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: Done.`; `CHECK-NOT: WARNING: ThreadSanitizer`.
