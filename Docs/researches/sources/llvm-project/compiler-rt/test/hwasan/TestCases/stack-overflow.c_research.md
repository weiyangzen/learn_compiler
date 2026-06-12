# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/stack-overflow.c

## Purpose

This source is a HWAddressSanitizer regression test for stack overflow handling, threaded sanitizer behavior. The file-level comments state: Stack histories currently are not recorded on x86.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `c`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` matches diagnostics with FileCheck.

## Dependencies

The source has no explicit includes and relies on compiler builtins or declarations in the test body. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `XFAIL: target=x86_64{{.*}}`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`, `CHECK-NEXT`. Feature annotations constrain where the signal is meaningful: `XFAIL: target=x86_64{{.*}}`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 -g %s -o %t && not %run %t 2>&1 | FileCheck %s; %clang_hwasan -O3 -g %s -o %t && not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
