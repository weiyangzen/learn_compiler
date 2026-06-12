# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/main_tid.mm

## Purpose
tests ThreadSanitizer behavior for `main_tid`; lit directives include CHECK, RUN. Source comments indicate: Required for dyld macOS 12.0+.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `pthread_mutex_init`, `pthread_mutex_unlock`, `__tsan_on_report`, `__tsan_get_report_thread`. Local functions/classes: `__tsan_on_report(void *report)`, `main()`. Data structures/globals detected: `tid`, `running`, `parent_tid`.

## Control Flow
Defined entry/helper units include `__tsan_on_report(void *report)`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 52 lines, 1415 bytes. Directive mix: 2 `RUN`, 5 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: Hello world.`; `CHECK: pthread_threadid_np = [[ADDR:[0-9]+]]`; `CHECK: WARNING: ThreadSanitizer`; `CHECK: tid = 0, os_id = [[ADDR]]`; `CHECK: Done.`.
