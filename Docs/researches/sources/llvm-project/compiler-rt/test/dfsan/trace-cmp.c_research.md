# Research: sources/llvm-project/compiler-rt/test/dfsan/trace-cmp.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/trace-cmp.c` validates DFSan behavior for the `trace-cmp` test case.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `dfsan_label`, `printf`. File-local functions or entry points: `__dfsw___sanitizer_cov_trace_const_cmp4`, `__dfsw___sanitizer_cov_trace_cmp8`, `main`. Includes: `stdio.h`, `stdint.h`, `stdlib.h`, `sanitizer/dfsan_interface.h`. Macros/data constants: no file-local macros. The most important observable checks are: MAIN; const_cmp4 42 0; cmp8 0 0; SWITCH OK; DONE.

## Control Flow

The test starts from `__dfsw___sanitizer_cov_trace_const_cmp4` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. notable literals or tokens include `const_cmp4 %d %d\n`, `cmp8 %d %d\n`, `MAIN\n`, `SWITCH OK\n`, `DONE\n`.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`stdio.h`, `stdint.h`, `stdlib.h`, `sanitizer/dfsan_interface.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan -fsanitize-coverage=trace-pc-guard,pc-table,func,trace-cmp %s -o %t; %run %t 2>&1 | FileCheck %s No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
