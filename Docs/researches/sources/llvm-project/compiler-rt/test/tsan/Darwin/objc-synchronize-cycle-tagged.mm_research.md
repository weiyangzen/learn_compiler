# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/objc-synchronize-cycle-tagged.mm

## Purpose
tests ThreadSanitizer behavior for `objc-synchronize-cycle-tagged`; lit directives include RUN. Source comments indicate: obj -> num1 (includes num2).

## Important APIs/Data Structures
Targeted APIs/symbols: `new`. Local functions/classes: `isTaggedPtr(id obj)`, `main(int argc, char* argv[])`. Data structures/globals detected: `arg`.

## Control Flow
Defined entry/helper units include `isTaggedPtr(id obj)`, `main(int argc, char* argv[])`. Control flow notable for assertion-based validation, Objective-C autorelease scope.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 42 lines, 1004 bytes. Directive mix: 3 `RUN`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation -fobjc-arc`; `RUN: %run %t 6 2>&1 | FileCheck %s --check-prefix=SIX`; `RUN: not %run %t 7 2>&1 | FileCheck %s --check-prefix=SEVEN`.
