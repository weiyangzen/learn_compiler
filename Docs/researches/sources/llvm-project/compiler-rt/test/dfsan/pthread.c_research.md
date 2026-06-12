# Research: sources/llvm-project/compiler-rt/test/dfsan/pthread.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/pthread.c` checks DFSan label behavior across pthread creation, argument passing, return values, and thread-local execution.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `dfsan_get_label`, `dfsan_print_origin_trace`, `dfsan_set_label`, `pthread_t`, `pthread_create`, `pthread_join`. File-local functions or entry points: `main`. Includes: `sanitizer/dfsan_interface.h`, `assert.h`, `pthread.h`, `string.h`. Macros/data constants: no file-local macros. The most important observable checks are: Taint value 0x8 {{.*}} origin tracking (); Origin value: {{.*}}, Taint value was stored to memory at; #0 {{.*}} in ThreadFn.dfsan {{.*}}pthread.c:[[@LINE-21]]; Origin value: {{.*}}, Taint value was stored to memory at; #0 {{.*}} in ThreadFn.dfsan {{.*}}pthread.c:[[@LINE-26]]; Origin value: {{.*}}, Taint value was created at.

## Control Flow

The test starts from `main` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. the interesting path is encoded in the file-local assertions, checks, or lit commands.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`sanitizer/dfsan_interface.h`, `assert.h`, `pthread.h`, `string.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan %s -o %t && %run %t; %clang_dfsan -gmlt -mllvm -dfsan-track-origins=1 %s -o %t && \; %run %t >%t.out 2>&1; FileCheck %s < %t.out No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
