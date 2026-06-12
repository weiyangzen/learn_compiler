# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/libcxx-future.mm

## Purpose
tests ThreadSanitizer behavior for `libcxx-future`; lit directives include RUN, CHECK, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`. Local functions/classes: `main(int argc, const char *argv[])`. Data structures/globals detected: `i`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`. Control flow notable for FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `<iostream>`, `<future>`, `<vector>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 30 lines, 626 bytes. Directive mix: 2 `RUN`, 2 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan %s -o %t`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK-NOT: WARNING: ThreadSanitizer`; `CHECK: Done.`.
