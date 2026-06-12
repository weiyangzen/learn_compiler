# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/osatomics-bitops.mm

## Purpose
tests ThreadSanitizer behavior for `osatomics-bitops`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`. Local functions/classes: `main(int argc, const char *argv[])`. Data structures/globals detected: `value`, `ret`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`. Control flow notable for FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 34 lines, 1028 bytes. Directive mix: 2 `RUN`, 6 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation -std=c++11`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: value = 0, ret = 1`; `CHECK: value = 8, ret = 0`; `CHECK: value = 0, ret = 1`; `CHECK: value = 2048, ret = 0`; `CHECK: value = 3072, ret = 0`; `CHECK: value = 1024, ret = 1`.
