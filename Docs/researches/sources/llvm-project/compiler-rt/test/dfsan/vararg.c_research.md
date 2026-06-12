# Research: sources/llvm-project/compiler-rt/test/dfsan/vararg.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/vararg.c` validates DFSan vararg ABI handling for tainted arguments passed through variadic functions.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `printf`. File-local functions or entry points: `do_nothing`, `main`. Includes: `stdio.h`. Macros/data constants: no file-local macros. The most important observable checks are: FATAL: DataFlowSanitizer: unsupported indirect call to vararg function printf.

## Control Flow

The test starts from `do_nothing` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. notable literals or tokens include `hello %s\n`, `world`.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`stdio.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan %s -o %t; not %run %t 2>&1 | FileCheck %s; %run %t foo No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
