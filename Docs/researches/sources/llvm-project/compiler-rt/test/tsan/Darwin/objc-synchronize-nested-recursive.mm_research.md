# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/objc-synchronize-nested-recursive.mm

## Purpose
tests ThreadSanitizer behavior for `objc-synchronize-nested-recursive`; lit directives include CHECK, RUN, CHECK-NOT.

## Important APIs/Data Structures
Targeted APIs/symbols: `new`. Local functions/classes: `main()`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for FileCheck validation, Objective-C autorelease scope.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 35 lines, 663 bytes. Directive mix: 2 `RUN`, 3 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation -fobjc-arc`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: nested 1-1`; `CHECK: nested 1-2-1-2`; `CHECK-NOT: ThreadSanitizer`; `CHECK: PASS`.
