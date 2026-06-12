# Research: sources/llvm-project/compiler-rt/test/dfsan/struct.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/struct.c` covers DFSan label propagation through structs, field access, and aggregate return or argument handling.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `dfsan_label`, `dfsan_set_label`, `dfsan_read_label`. File-local functions or entry points: `make_pair`, `copy_pair1`, `copy_pair2`, `main`. Includes: `assert.h`, `sanitizer/dfsan_interface.h`. Macros/data constants: no file-local macros. The most important observable checks are: i1_label == (i_label | ptr_label); ptr1_label == (i_label | ptr_label); i1_label == i_label; ptr1_label == ptr_label; i2_label == (i_label | ptr_label); ptr2_label == (i_label | ptr_label).

## Control Flow

The test starts from `make_pair` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. the interesting path is encoded in the file-local assertions, checks, or lit commands.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`assert.h`, `sanitizer/dfsan_interface.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan %s -O1 -o %t && %run %t; %clang_dfsan %s -O0 -DO0 -o %t && %run %t No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
