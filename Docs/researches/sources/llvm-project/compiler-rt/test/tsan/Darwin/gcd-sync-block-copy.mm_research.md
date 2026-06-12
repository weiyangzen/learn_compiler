# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/gcd-sync-block-copy.mm

## Purpose
tests ThreadSanitizer behavior for `gcd-sync-block-copy`; lit directives include RUN, CHECK, CHECK-NOT. Source comments indicate: This test verifies that dispatch_sync() doesn't actually copy the block under TSan (without TSan, it doesn't)..

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_queue_create`, `dispatch_sync`. Local functions/classes: `main(int argc, const char* argv[])`, `objc retain`.

## Control Flow
Defined entry/helper units include `main(int argc, const char* argv[])`, `objc retain`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 38 lines, 1004 bytes. Directive mix: 4 `RUN`, 1 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clang_tsan %s -o %t_no_tsan   -framework Foundation -fno-sanitize=thread`; `RUN: %clang_tsan %s -o %t_with_tsan -framework Foundation`; `RUN: %run %t_no_tsan   2>&1 | FileCheck %s`; `RUN: %run %t_with_tsan 2>&1 | FileCheck %s`; `CHECK: Done.`; `CHECK-NOT: WARNING: ThreadSanitizer`.
