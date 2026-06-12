# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/objc-double-property.mm

## Purpose
tests ThreadSanitizer behavior for `objc-double-property`; lit directives include RUN, CHECK.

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
Source size: 21 lines, 581 bytes. Directive mix: 4 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_tsan -O0 %s -o %t -framework Foundation && %run %t 2>&1 | FileCheck %s`; `RUN: %clangxx_tsan -O1 %s -o %t -framework Foundation && %run %t 2>&1 | FileCheck %s`; `RUN: %clangxx_tsan -O2 %s -o %t -framework Foundation && %run %t 2>&1 | FileCheck %s`; `RUN: %clangxx_tsan -O3 %s -o %t -framework Foundation && %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world`.
