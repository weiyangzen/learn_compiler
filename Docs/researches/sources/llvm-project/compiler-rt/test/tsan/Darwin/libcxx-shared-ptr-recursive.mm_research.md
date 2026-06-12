# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/libcxx-shared-ptr-recursive.mm

## Purpose
tests ThreadSanitizer behavior for `libcxx-shared-ptr-recursive`; lit directives include CHECK, RUN, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `new`. Local functions/classes: `main(int argc, const char *argv[])`. Data structures/globals detected: `InnerStruct`, `MyStruct`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`. Control flow notable for FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 36 lines, 725 bytes. Directive mix: 2 `RUN`, 4 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: ~MyStruct`; `CHECK: ~InnerStruct`; `CHECK: Done.`; `CHECK-NOT: WARNING: ThreadSanitizer`.
