# Research: sources/llvm-project/compiler-rt/test/dfsan/sigaction_stress_test.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/sigaction_stress_test.c` stress-tests DFSan signal handling under repeated asynchronous delivery.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `sigaction`, `dfsan_interface`, `dfsan_label`, `dfsan_get_label`, `dfsan_set_label`. File-local functions or entry points: `f`, `g`, `SignalHandler`, `main`. Includes: `signal.h`, `stdarg.h`, `sanitizer/dfsan_interface.h`, `assert.h`, `sys/time.h`, `stdio.h`. Macros/data constants: no file-local macros. The most important observable checks are: r_label == 8 || r_label == 0; signo == SIGPROF.

## Control Flow

The test starts from `f` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. the interesting path is encoded in the file-local assertions, checks, or lit commands.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`signal.h`, `stdarg.h`, `sanitizer/dfsan_interface.h`, `assert.h`, `sys/time.h`, `stdio.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clangxx_dfsan %s -o %t && %run %t; %clangxx_dfsan -mllvm -dfsan-track-origins=1 %s -o %t && %run %t; %clangxx_dfsan -mllvm -dfsan-track-origins=1 -mllvm -dfsan-instrument-with-call-threshold=0 %s -o %t && %run %t No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
