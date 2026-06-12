# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/mach_vm_allocate.c

## Purpose
tests ThreadSanitizer behavior for `mach_vm_allocate`; lit directives include RUN, UNSUPPORTED, CHECK. Source comments indicate: Test that mach_vm_[de]allocate resets shadow memory status. <mach/mach_vm.h> is not provided by the simulator SDK..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `printf`, `pthread_create`, `pthread_join`. Local functions/classes: `alloc_fixed(int *ptr)`, `dealloc(int *ptr)`, `try_realloc_on_same_address()`, `main(int argc, const char *argv[])`. Data structures/globals detected: `success`, `i`.

## Control Flow
Defined entry/helper units include `alloc_fixed(int *ptr)`, `dealloc(int *ptr)`, `try_realloc_on_same_address()`, `main(int argc, const char *argv[])`. Control flow notable for thread creation, FileCheck validation, assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<mach/mach.h>`, `<mach/mach_vm.h>`, `<pthread.h>`, `<assert.h>`, `<stdio.h>`, `"../test.h"`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 89 lines, 2253 bytes. Directive mix: 2 `RUN`, 1 `UNSUPPORTED`, 1 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t`; `RUN: %run %t 2>&1 | FileCheck %s --implicit-check-not='ThreadSanitizer'`; `UNSUPPORTED: iossim`; `CHECK: Done.`.
