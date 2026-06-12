# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/libcxx-shared-ptr-stress.mm

## Purpose
tests ThreadSanitizer behavior for `libcxx-shared-ptr-stress`; lit directives include CHECK, RUN, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_group_async`, `dispatch_group_create`, `dispatch_group_wait`, `fprintf`, `new`. Local functions/classes: `shared_call()`, `weak_call()`, `~MyStruct()`, `main(int argc, const char *argv[])`. Data structures/globals detected: `MyStruct`, `self_counter`, `n`, `i`, `j`.

## Control Flow
Defined entry/helper units include `shared_call()`, `weak_call()`, `~MyStruct()`, `main(int argc, const char *argv[])`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation, assertion-based validation, looped exercising.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 77 lines, 2403 bytes. Directive mix: 2 `RUN`, 4 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: shared_call_counter = 1000000`; `CHECK: destructor_counter = 1000`; `CHECK: Done.`; `CHECK-NOT: WARNING: ThreadSanitizer`.
