# Research: sources/llvm-project/compiler-rt/test/msan/strlen_of_shadow.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/strlen_of_shadow.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `strlen_of_shadow.cpp` / strlen of shadow, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

External C/C++/POSIX APIs under test: `strlen`.

Headers show dependencies on `assert.h`, `stdint.h`, `stdio.h`, `string.h`, `stdlib.h`, `test.h`.

Preprocessor feature switches/macros include `defined`, `LINEARIZE_MEM`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, #elif x5, often matching separate `RUN` macro variants. The lit flow has 1 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `stdint.h`, `stdio.h`, `string.h`, `stdlib.h`, `test.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

Platform annotations: XFAIL: target={{.*freebsd.*}}.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 %s -o %t && %run %t.

The source declares gating annotations: XFAIL: target={{.*freebsd.*}}.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
