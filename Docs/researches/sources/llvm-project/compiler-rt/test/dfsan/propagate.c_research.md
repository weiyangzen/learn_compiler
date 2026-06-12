# Research: sources/llvm-project/compiler-rt/test/dfsan/propagate.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/propagate.c` validates that DataFlowSanitizer labels propagate through arithmetic, struct storage, and union-label construction.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `dfsan_union`, `dfsan_label`, `dfsan_set_label`, `dfsan_get_label`, `dfsan_has_label`, `dfsan_read_label`. File-local functions or entry points: `main`. Includes: `sanitizer/dfsan_interface.h`, `assert.h`. Macros/data constants: no file-local macros. The most important observable checks are: dfsan_union(0, 0) == 0; dfsan_has_label(ij_label, i_label); dfsan_has_label(ij_label, j_label); !dfsan_has_label(ij_label, k_label); dfsan_union(i_label, j_label) == ij_label; dfsan_union(j_label, i_label) == ij_label.

## Control Flow

The test starts from `main` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. the interesting path is encoded in the file-local assertions, checks, or lit commands.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`sanitizer/dfsan_interface.h`, `assert.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan %s -o %t && %run %t No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
