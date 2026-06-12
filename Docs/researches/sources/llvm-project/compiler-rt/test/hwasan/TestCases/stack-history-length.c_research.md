# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/stack-history-length.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-return instrumentation. The file-level comments state: Run the same tests as above, but using the __hwasan_add_frame_record libcall. The output should be the exact same. Stack histories are currently not recorded on x86.

## Important APIs and Data Structures

Entry points/helpers: `USE`, `FUNC0`, `FUNC`, `OOB`, `main`. Stateful globals/buffers include `four`, `x`, `y`, `X`. Important runtime/library APIs exercised include `__hwasan_add_frame_record`, `__hwasan_tag_pointer`. Header dependencies expose `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 6 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments. Helper functions such as `FUNC0`, `FUNC`, `OOB`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `XFAIL: target=x86_64{{.*}}`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 6 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `XFAIL: target=x86_64{{.*}}`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O1 %s -o %t; %env_hwasan_opts=stack_history_size=2048 not %run %t 2045 2>&1 | FileCheck %s --check-prefix=YES; %env_hwasan_opts=stack_history_size=2048 not %run %t 2047 2>&1 | FileCheck %s --check-prefix=NO`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
