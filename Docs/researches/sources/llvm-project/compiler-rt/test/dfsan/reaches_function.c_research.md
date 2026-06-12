# Research: sources/llvm-project/compiler-rt/test/dfsan/reaches_function.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/reaches_function.c` exercises DFSan origin/label reachability reporting for data that flows into functions.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `dfsan_label`, `dfsan_origin`, `dfsan_print_origin_id_trace`, `printf`, `dfsan_set_reaches_function_callback`, `dfsan_set_label`. File-local functions or entry points: `my_dfsan_reaches_function_callback`, `add`, `main`. Includes: `assert.h`, `stdio.h`, `string.h`, `sanitizer/dfsan_interface.h`. Macros/data constants: no file-local macros. The most important observable checks are: reaches_function.c:[[# @LINE - 1]] add.dfsan; reaches_function.c:[[# @LINE - 1]] main.

## Control Flow

The test starts from `my_dfsan_reaches_function_callback` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. the interesting path is encoded in the file-local assertions, checks, or lit commands.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`assert.h`, `stdio.h`, `string.h`, `sanitizer/dfsan_interface.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan -fno-sanitize=dataflow -O2 -fPIE -DCALLBACKS -c %s -o %t-callbacks.o; %clang_dfsan -gmlt -fsanitize-ignorelist=%S/Inputs/flags_abilist.txt -O2 -mllvm -dfsan-reaches-function-callbacks=1 %s %t-callbacks.o -o %t; %run %t 2>&1 | FileCheck %s; %clang_dfsan -fno-sanitize=dataflow -O2 -fPIE -DCALLBACKS -DORIGIN_TRACKING -c %s -o %t-callbacks.o No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
