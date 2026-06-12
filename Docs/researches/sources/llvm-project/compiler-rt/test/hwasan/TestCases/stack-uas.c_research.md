# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/stack-uas.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-scope instrumentation, use-after-return instrumentation, threaded sanitizer behavior, symbolization output. The file-level comments state: Tests use-after-scope detection and reporting. Run the same test as above, but using the __hwasan_add_frame_record libcall. The output should be the exact same.

## Important APIs and Data Structures

Entry points/helpers: `USE`, `Unrelated1`, `Unrelated2`, `Unrelated3`, `buggy`, `main`. Stateful globals/buffers include `A`, `BB`, `CCC`, `zzz`, `yyy`, `p`. Macros used to shape the test include `BUFFER_SIZE`. Important runtime/library APIs exercised include `__hwasan_add_frame_record`, `__hwasan_tag_pointer`. Header dependencies expose `assert.h`, `sanitizer/hwasan_interface.h`, `stdio.h`.

## Control Flow

The lit script builds and runs the program through 8 `RUN:` directives. At runtime, `main` matches diagnostics with FileCheck. Helper functions such as `Unrelated1`, `Unrelated2`, `Unrelated3`, `buggy`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `assert.h`, `sanitizer/hwasan_interface.h`, `stdio.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`, `%env_hwasan_opts`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `XFAIL: target=x86_64{{.*}}`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

There are 8 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`, `CHECK-NEXT`. Feature annotations constrain where the signal is meaningful: `XFAIL: target=x86_64{{.*}}`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 -g %s -o %t && not %run %t 2>&1 | FileCheck %s; %clang_hwasan -O2 -g %s -o %t && not %run %t 2>&1 | FileCheck %s; %clang_hwasan -O2 -g %s -DBUFFER_SIZE=1000000 -o %t && not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
