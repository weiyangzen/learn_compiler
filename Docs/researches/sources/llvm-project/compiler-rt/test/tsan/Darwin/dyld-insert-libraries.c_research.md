# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/dyld-insert-libraries.c

## Purpose
tests ThreadSanitizer behavior for `dyld-insert-libraries`; lit directives include CHECK, RUN, XFAIL. Source comments indicate: Test that dyld interposition works in the presence of DYLD_INSERT_LIBRARIES. Additionally, the injected library also has a pthread introspection hook that calls intercepted APIs before and after calling through to the TSan hook..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `pthread_create`, `pthread_join`, `strlcpy`. Local functions/classes: `pthread_introspection_hook(unsigned int event, pthread_t thread, void *addr, si...)`, `__library_initializer(void)`, `main()`. Data structures/globals detected: `name`, `name2`.

## Control Flow
Defined entry/helper units include `pthread_introspection_hook(unsigned int event, pthread_t thread, void *addr, si...)`, `__library_initializer(void)`, `main()`. Control flow notable for thread creation, FileCheck validation, assertion-based validation.

## Dependencies
direct includes/imports: `<assert.h>`, `<pthread.h>`, `<stdio.h>`, `<string.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 112 lines, 3863 bytes. Directive mix: 3 `RUN`, 1 `XFAIL`, 8 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t`; `RUN: %clang_tsan %s -o %t.dylib -fno-sanitize=thread -dynamiclib -DSHARED_LIB`; `RUN: env DYLD_INSERT_LIBRARIES=%t.dylib %run %t 2>&1 | FileCheck %s --implicit-check-not='ThreadSanitizer'`; `XFAIL: darwin-remote`; `CHECK: __library_initializer`; `CHECK: main`; `CHECK: THREAD_CREATE`; `CHECK: THREAD_CREATE    [[CHILD:0x[0-9a-f]+]]`.
