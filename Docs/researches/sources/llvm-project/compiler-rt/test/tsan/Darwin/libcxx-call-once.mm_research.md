# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/libcxx-call-once.mm

## Purpose
tests ThreadSanitizer behavior for `libcxx-call-once`; lit directives include RUN, CHECK, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`. Local functions/classes: `thread_func()`, `main(int argc, const char *argv[])`. Data structures/globals detected: `my_global`, `val`.

## Control Flow
Defined entry/helper units include `thread_func()`, `main(int argc, const char *argv[])`. Control flow notable for FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 34 lines, 650 bytes. Directive mix: 2 `RUN`, 2 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation -std=c++11`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK-NOT: WARNING: ThreadSanitizer`; `CHECK: Done.`.
