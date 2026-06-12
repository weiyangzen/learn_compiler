# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/objc-simple.mm

## Purpose
tests ThreadSanitizer behavior for `objc-simple`; lit directives include RUN, CHECK, CHECK-NOT. Source comments indicate: Test that a simple Obj-C program runs and exits without any warnings..

## Important APIs/Data Structures
Local functions/classes: `main()`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 13 lines, 299 bytes. Directive mix: 2 `RUN`, 1 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world`; `CHECK-NOT: WARNING: ThreadSanitizer`.
