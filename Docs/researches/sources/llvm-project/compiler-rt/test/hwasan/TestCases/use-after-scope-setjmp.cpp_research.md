# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/use-after-scope-setjmp.cpp

## Purpose

This source is a HWAddressSanitizer regression test for use-after-scope instrumentation, setjmp/longjmp stack handling. The file-level comments state: Fool the compiler so it cannot deduce noreturn.

## Important APIs and Data Structures

Entry points/helpers: `jump`, `target`, `main`. Stateful globals/buffers include `jbuf`, `buf`. Important runtime/library APIs exercised include `__hwasan_tag_pointer`, `__hwasan_test_shadow`, `setjmp`, `longjmp`. Header dependencies expose `sanitizer/hwasan_interface.h`, `setjmp.h`, `stdlib.h`, `string.h`, `sys/types.h`, `unistd.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` jumps across stack frames. Helper functions such as `target`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `setjmp.h`, `stdlib.h`, `string.h`, `sys/types.h`, `unistd.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan  -mllvm -hwasan-use-stack-safety=0 -O2 %s -o %t && \; %run %t 2>&1`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
