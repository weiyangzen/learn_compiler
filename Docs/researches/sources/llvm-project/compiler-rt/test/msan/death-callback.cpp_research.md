# Research: sources/llvm-project/compiler-rt/test/msan/death-callback.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/death-callback.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `death-callback.cpp` / death callback, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `cb`, `main`.

Notable globals or test data: `p`.

Sanitizer/runtime APIs exercised: `__msan_set_death_callback`.

External C/C++/POSIX APIs under test: `malloc`, `free`.

Headers show dependencies on `sanitizer/msan_interface.h`, `stdio.h`, `stdlib.h`.

Preprocessor feature switches/macros include `MSANCB_SET`, `MSANCB_CLEAR`, `ERROR`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x3, #ifdef x3, if ( x1, often matching separate `RUN` macro variants. The lit flow has 8 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `stdio.h`, `stdlib.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -DERROR %s -o %t && not %run %t 2>&1 | \; RUN:     FileCheck %s --check-prefix=CHECK --check-prefix=CHECK-NOCB; RUN: %clangxx_msan -DERROR -DMSANCB_SET %s -o %t && not %run %t 2>&1 | \; ... (8 total).

FileCheck/diagnostic anchors include 3 annotated expectation line(s), covering prefixes or messages such as: CHECK-CB: msan-death-callback; CHECK-NOCB-NOT: msan-death-callback; CHECK-NOT: done.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
