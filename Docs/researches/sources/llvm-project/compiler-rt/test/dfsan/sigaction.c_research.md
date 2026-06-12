# Research: sources/llvm-project/compiler-rt/test/dfsan/sigaction.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/sigaction.c` tests DFSan signal-wrapper handling for sigaction-installed handlers and signal masks.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `dfsan_get_label`, `dfsan_read_label`, `dfsan_set_label`, `sigaction`. File-local functions or entry points: `SignalHandler`, `SignalAction`, `main`. Includes: `sanitizer/dfsan_interface.h`, `assert.h`, `signal.h`, `string.h`, `sys/types.h`, `unistd.h`. Macros/data constants: no file-local macros. The most important observable checks are: dfsan_get_label(signo) == 0; dfsan_get_label(si) == 0; dfsan_get_label(uc) == 0; 0 == dfsan_read_label(si, sizeof(*si)); 0 == dfsan_read_label(uc, sizeof(ucontext_t)); dfsan_get_label(r) == 0.

## Control Flow

The test starts from `SignalHandler` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. the interesting path is encoded in the file-local assertions, checks, or lit commands.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`sanitizer/dfsan_interface.h`, `assert.h`, `signal.h`, `string.h`, `sys/types.h`, `unistd.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan -DUSE_SIGNAL_ACTION -Wno-error=int-conversion %s -o %t && %run %t; %clang_dfsan -Wno-error=int-conversion %s -o %t && %run %t No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
