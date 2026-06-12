# Research: sources/llvm-project/compiler-rt/test/msan/strndup.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/strndup.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `strndup.cpp` / strndup, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `kString`.

Sanitizer/runtime APIs exercised: `__msan_poison`, `__msan_test_shadow`.

External C/C++/POSIX APIs under test: `strndup`, `free`.

Headers show dependencies on `assert.h`, `stdlib.h`, `string.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `stdlib.h`, `string.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

Platform annotations: UNSUPPORTED: target={{.*windows-msvc.*}}.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -o %t && not %run %t 2>&1 | FileCheck --check-prefix=ON %s; RUN: %clangxx_msan %s -o %t && env MSAN_OPTIONS=intercept_strndup=0 %run %t 2>&1 | FileCheck --check-prefix=OFF --allow-empty %s; RUN: %clangxx_msan -O3 -xc %s -o %t && not %run %t 2>&1 | FileCheck --check-prefix=ON %s.

The source declares gating annotations: UNSUPPORTED: target={{.*windows-msvc.*}}.

Relevant compiler/runtime knobs visible in the file include `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
