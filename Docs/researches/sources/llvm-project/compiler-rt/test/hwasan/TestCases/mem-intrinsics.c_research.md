# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/mem-intrinsics.c

## Purpose

This source is a HWAddressSanitizer regression test for memory intrinsic interception. The file-level comments state: WRITE: ERROR: HWAddressSanitizer: tag-mismatch on address WRITE: WRITE of size 32 at {{.*}} tags: [[PTR_TAG:..]]/[[MEM_TAG:..]] (ptr/mem) WRITE: Invalid access starting at offset 16

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `Q`, `P`. Important runtime/library APIs exercised include `memcpy`, `memmove`, `memset`. Header dependencies expose `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`.

## Control Flow

The lit script builds and runs the program through 4 `RUN:` directives. At runtime, `main` calls intercepted memory routines.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`, `%env_hwasan_opts`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: pointer-tagging`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Compiler intrinsic lowering can bypass the intended interceptor unless optimization and built-in settings are controlled by the `RUN:` lines.

## Test and Build Signals

There are 4 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `REQUIRES: pointer-tagging`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -DTEST_NO=1 -mllvm -hwasan-instrument-mem-intrinsics -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=WRITE; %clang_hwasan %s -DTEST_NO=2 -mllvm -hwasan-instrument-mem-intrinsics -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=READ; %clang_hwasan %s -DTEST_NO=3 -ml...`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
