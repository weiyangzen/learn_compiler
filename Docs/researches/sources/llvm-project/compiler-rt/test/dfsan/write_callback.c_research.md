# Research: sources/llvm-project/compiler-rt/test/dfsan/write_callback.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/write_callback.c` tests DFSan write-callback integration and label visibility during write interception.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `write`, `dfsan_set_write_callback`, `dfsan_interface`, `strlen`. File-local functions or entry points: `write_callback`, `write_string_to_stdout`, `test_can_write_without_callback`, `test_can_write_with_callback`, `test_failing_write_runs_callback`, `main`. Includes: `sanitizer/dfsan_interface.h`, `assert.h`, `fcntl.h`, `stdio.h`, `string.h`, `unistd.h`. Macros/data constants: no file-local macros. The most important observable checks are: Test that writes work without callback.; Test that writes work with callback.; Writes work after the callback is removed..

## Control Flow

The test starts from `write_callback` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. notable literals or tokens include `Test that writes work without callback.\n`, `Test that writes work with callback.\n`, `Writes work after the callback is removed.\n`, `/dev/null`, `This text will fail to be written.\n`.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`sanitizer/dfsan_interface.h`, `assert.h`, `fcntl.h`, `stdio.h`, `string.h`, `unistd.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: %clang_dfsan %s -o %t && %run %t | FileCheck %s requires: stable-runtime Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
