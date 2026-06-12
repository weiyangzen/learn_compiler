# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/objc-synchronize-cycle.mm

## Purpose
tests ThreadSanitizer behavior for `objc-synchronize-cycle`; lit directives include RUN, CHECK. Source comments indicate: obj1 -> obj2.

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
Source size: 31 lines, 789 bytes. Directive mix: 4 `RUN`, 1 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t -framework Foundation -fobjc-arc`; `RUN: not %run %t 2>&1 | FileCheck %s`; `RUN: %env_tsan_opts=detect_deadlocks=1 not %run %t 2>&1 | FileCheck %s`; `RUN: %env_tsan_opts=detect_deadlocks=0     %run %t 2>&1 | FileCheck %s --check-prefix=DISABLED`; `CHECK: ThreadSanitizer: lock-order-inversion (potential deadlock)`.
