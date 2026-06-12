# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/stale_stack_leak.cpp

## Purpose

This source is a LeakSanitizer regression test for allocator interception, runtime diagnostic printing, leak detection. The file-level comments state: Test that out-of-scope local variables are ignored by LSan. LSan-in-ASan fails at -O0 on aarch64, because the stack use-after-return instrumentation stashes the argument to `PutPointerOnStaleStack` on the stack

## Important APIs and Data Structures

Entry points/helpers: `main`, `ConfirmPointerHasSurvived`. Important runtime/library APIs exercised include `malloc`. Header dependencies expose `stdio.h`, `stdlib.h`, `sanitizer_common/print_address.h`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` allocates and releases memory, matches diagnostics with FileCheck. Helper functions such as `ConfirmPointerHasSurvived` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `sanitizer_common/print_address.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: i686,target={{(x86|powerpc64|arm|s390x).*}}`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: i686,target={{(x86|powerpc64|arm|s390x).*}}`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -O1 %s -o %t; %env_lsan_opts="report_objects=1:use_registers=0:use_stacks=1" not %run %t 2>&1 | FileCheck %s; %env_lsan_opts="report_objects=1:use_registers=0:use_stacks=1:exitcode=0" %run %t 2>&1 | FileCheck --check-prefix=CHECK-sanity %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
