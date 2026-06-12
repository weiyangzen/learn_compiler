# Research: sources/llvm-project/compiler-rt/test/dfsan/sscanf.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/sscanf.c` verifies DFSan interceptors for sscanf-style formatted input and output labels.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `sscanf`. File-local functions or entry points: `main`. Includes: `assert.h`, `stdio.h`. Macros/data constants: no file-local macros. The most important observable checks are: r == 0; a == 42; b == 99; r == 2; r == 1; n == 3.

## Control Flow

The test starts from `main` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. notable literals or tokens include `10000000000-100000000000 rw-p 00000000 00:00 0`, `Garbage text before, %ld, Garbage text after`, `abc42 cat 99`, `abc%d cat %d`, `abc%d dog %d`.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`assert.h`, `stdio.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan %s -o %t && %run %t No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
