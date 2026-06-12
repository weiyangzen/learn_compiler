# Research: sources/llvm-project/compiler-rt/test/msan/wcsncpy.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/wcsncpy.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `wcsncpy.cpp` / wcsncpy, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `s2`, `s3`, `s4`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`, `__msan_allocated_memory`, `__msan_check_mem_is_initialized`.

External C/C++/POSIX APIs under test: `wcsncpy`.

Headers show dependencies on `assert.h`, `wchar.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `wchar.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

Platform annotations: XFAIL: target=mips{{.*}}.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-memory-track-origins -O0 %s -o %t && not %run %t >%t.out 2>&1; RUN: FileCheck %s < %t.out && FileCheck %s < %t.out.

FileCheck/diagnostic anchors include 9 annotated expectation line(s), covering prefixes or messages such as: CHECK:  Uninitialized bytes in __msan_check_mem_is_initialized; CHECK:  WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK:    in main {{.*}}wcsncpy.cpp:28; CHECK:  Uninitialized value was stored to memory at; CHECK:    in {{[^\s]*}}wcsncpy; ... .

The source declares gating annotations: XFAIL: target=mips{{.*}}.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
