# Research: sources/llvm-project/compiler-rt/test/msan/msan_print_shadow_on_outlined_check.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/msan_print_shadow_on_outlined_check.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `msan_print_shadow_on_outlined_check.cpp` / msan print shadow on outlined check, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `a`, `b`, `c`.

Sanitizer/runtime APIs exercised: `__msan_print_shadow`.

Headers show dependencies on `ctype.h`, `stdio.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x1, often matching separate `RUN` macro variants. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `ctype.h`, `stdio.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `-mllvm`, `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.

Platform annotations: REQUIRES: x86_64-target-arch.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-recover=memory -mllvm -msan-instrumentation-with-call-threshold=0 -g %s -o %t \; RUN:   && not env MSAN_OPTIONS=verbosity=1 %run %t 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 6 annotated expectation line(s), covering prefixes or messages such as: CHECK: Shadow value (16 bytes): ffffffff ffffffff ffff0000 00000000; CHECK: Shadow value (8 bytes): ffffffff ffffffff; CHECK: Shadow value (8 bytes): ffff00ff ffffffff; CHECK: Shadow value (8 bytes): 00ffff00 ffffffff; CHECK: Shadow value (4 bytes): ffffffff; ... .

The source declares gating annotations: REQUIRES: x86_64-target-arch.

Relevant compiler/runtime knobs visible in the file include `-mllvm`, `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.
