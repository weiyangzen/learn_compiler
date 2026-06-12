# Research: sources/llvm-project/compiler-rt/test/dfsan/stack_trace.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/stack_trace.c` checks DFSan diagnostic stack traces for tainted-value reporting paths.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `dfsan_sprint_stack_trace`, `printf`, `strlen`. File-local functions or entry points: `main`. Includes: `assert.h`, `sanitizer/dfsan_interface.h`, `stdio.h`, `string.h`. Macros/data constants: `NOINLINE`. The most important observable checks are: ==OUTPUT==; #0 {{.*}} in main [[FILEPATH:.*]]/stack_trace.c:[[# @LINE - 5 ]]; ==EOS==; ==OUTPUT==; #0 {{.*}} in bar.dfsan [[FILEPATH]]/stack_trace.c:13; #9 {{.*}} in baz.dfsan [[FILEPATH]]/stack_trace.c:20.

## Control Flow

The test starts from `main` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. notable literals or tokens include `==OUTPUT==\n%s==EOS==\n`, `==TRUNCATED OUTPUT==\n%s==EOS==\n`, `Returned length: %zu\n`, `Actual length: %zu\n`, `Returned length with truncation: %zu\n`.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`assert.h`, `sanitizer/dfsan_interface.h`, `stdio.h`, `string.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan -gmlt %s -o %t && %run %t >%t.out 2>&1; FileCheck %s < %t.out No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
