# Research: sources/llvm-project/compiler-rt/test/msan/msan_print_shadow2.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/msan_print_shadow2.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `msan_print_shadow2.cpp` / msan print shadow2, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `x`.

Sanitizer/runtime APIs exercised: `__msan_print_shadow`.

Headers show dependencies on `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 6 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 -g %s -o %t && %run %t >%t.out 2>&1; RUN: FileCheck %s --check-prefix=CHECK --check-prefix=CHECK-NO-ORIGINS < %t.out; RUN: %clangxx_msan -fsanitize-memory-track-origins -O0 -g %s -o %t && %run %t >%t.out 2>&1; ... (6 total).

FileCheck/diagnostic anchors include 20 annotated expectation line(s), covering prefixes or messages such as: CHECK: Shadow map [0x{{.*}}, 0x{{.*}}) of [0x{{.*}}, 0x{{.*}}), 1 bytes:; CHECK-NO-ORIGINS:   0x{{.*}}: ff...... ........ ........ ........; CHECK-ORIGINS:   0x{{.*}}: ff...... ........ ........ ........  |A . . .|; CHECK-ORIGINS: Origin A (origin_id {{.*}}):; CHECK: Shadow map [0x{{.*}}, 0x{{.*}}) of [0x{{.*}}, 0x{{.*}}), 1 bytes:; ... .

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
