# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/norace-objcxx-run-time.mm

## Purpose
tests ThreadSanitizer behavior for `norace-objcxx-run-time`; lit directives include RUN, CHECK, CHECK-NOT. Source comments indicate: Check that we do not report races between: - Object retain and initialize - Object release and dealloc.

## Important APIs/Data Structures
Targeted APIs/symbols: `dispatch_async`, `dispatch_queue_create`, `new`. Local functions/classes: `main(int argc, const char *argv[])`, `objc init`, `objc accessMember`, `objc dealloc`, `objc initialize`. Data structures/globals detected: `NeedCleanup`, `x`, `v`, `local`, `InitializerAccessedGlobal`.

## Control Flow
Defined entry/helper units include `main(int argc, const char *argv[])`, `objc init`, `objc accessMember`, `objc dealloc`, `objc initialize`. Control flow notable for Grand Central Dispatch blocks, FileCheck validation.

## Dependencies
direct includes/imports: `"../test.h"`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 113 lines, 2629 bytes. Directive mix: 2 `RUN`, 1 `CHECK`, 1 `CHECK-NOT`. Representative lines: `RUN: %clang_tsan %s -lc++ -fobjc-arc -lobjc -o %t -framework Foundation`; `RUN: %env_tsan_opts=ignore_interceptors_accesses=1 %run %t 2>&1 | FileCheck %s`; `CHECK: Done.`; `CHECK-NOT: ThreadSanitizer: data race`.
