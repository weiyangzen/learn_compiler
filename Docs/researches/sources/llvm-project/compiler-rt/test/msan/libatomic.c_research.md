# Research: sources/llvm-project/compiler-rt/test/msan/libatomic.c

## Purpose

`sources/llvm-project/compiler-rt/test/msan/libatomic.c` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `libatomic.c` / libatomic, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `__attribute`, `main`, `copy`.

Notable globals or test data: `val`, `uninit`, `init`.

Sanitizer/runtime APIs exercised: `__msan_check_mem_is_initialized`.

Headers show dependencies on `sanitizer/msan_interface.h`, `stdatomic.h`.

Preprocessor feature switches/macros include `TEST_LOAD`, `TEST_STORE`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x2, #ifdef x2, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `stdatomic.h`.

literal test flags/substitutions: `%clang`, `%run`, `FileCheck`, `not %run`.

Platform annotations: UNSUPPORTED: powerpc64-target-arch; UNSUPPORTED: powerpc64le-target-arch.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clang_msan -fsanitize-memory-track-origins=2 %libatomic -DTEST_STORE -O0 %s -o %t && %run %t 2>&1; RUN: %clang_msan -fsanitize-memory-track-origins=0 %libatomic -DTEST_LOAD -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK; RUN: %clang_msan -fsanitize-memory-track-origins=2 %libatomic -DTEST_LOAD -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK --check-prefix=CHECK-SHADOW.

FileCheck/diagnostic anchors include 4 annotated expectation line(s), covering prefixes or messages such as: CHECK: MemorySanitizer: use-of-uninitialized-value; CHECK: #0 {{0x[a-f0-9]+}} in main{{.*}}libatomic.c:[[@LINE-8]]; CHECK-SHADOW: Uninitialized value was stored to memory at; CHECK-SHADOW: #0 {{0x[a-f0-9]+}} in copy{{.*}}libatomic.c:[[@LINE-6]].

The source declares gating annotations: UNSUPPORTED: powerpc64-target-arch; UNSUPPORTED: powerpc64le-target-arch.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%run`, `FileCheck`, `not %run`.
