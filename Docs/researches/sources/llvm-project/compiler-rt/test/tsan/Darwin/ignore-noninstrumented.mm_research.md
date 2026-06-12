# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/ignore-noninstrumented.mm

## Purpose
tests ThreadSanitizer behavior for `ignore-noninstrumented`; lit directives include RUN, CHECK, CHECK-RACE. Source comments indicate: Check that ignore_noninstrumented_modules=1 suppresses reporting races from system libraries on OS X. There are currently false positives coming from libxpc, libdispatch, CoreFoundation and others, because these libraries use.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `pthread_create`, `pthread_join`. Local functions/classes: `main(int argc, char *argv[])`. Data structures/globals detected: `global_buf`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 56 lines, 1827 bytes. Directive mix: 4 `RUN`, 2 `CHECK`, 1 `CHECK-RACE`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %env_tsan_opts=ignore_noninstrumented_modules=0 %deflake %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-RACE`; `RUN: %env_tsan_opts=ignore_noninstrumented_modules=1 %run %t 2>&1 | FileCheck %s`; `RUN: %env_tsan_opts=ignore_noninstrumented_modules=1 %deflake %run %t race 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=CHECK-RACE`; `CHECK: Hello world.`; `CHECK-RACE: SUMMARY: ThreadSanitizer: data race`; `CHECK: Done.`.
