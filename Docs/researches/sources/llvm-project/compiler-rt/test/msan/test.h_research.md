# Research: sources/llvm-project/compiler-rt/test/msan/test.h

## Purpose

`sources/llvm-project/compiler-rt/test/msan/test.h` is a shared header for nearby MemorySanitizer tests. It centralizes helpers, declarations, or macros that the listed tests use to trigger and observe sanitizer instrumentation.

## Important APIs and Data Structures

Functions/entry points: `SystemVMA`.

Notable globals or test data: `vma`, `SANITIZER_WORDSIZE`.

Preprocessor feature switches/macros include `SANITIZER_WORDSIZE`.

## Control Flow

The header has no standalone runtime flow. Including test files consume its declarations/macros, then their own `main` or callbacks invoke the helper behavior under sanitizer instrumentation.

## Dependencies

Dependencies are limited to the compiler-rt lit environment and standard language/runtime support visible from the source.

## Integration Points

Integrated by textual inclusion from sibling tests, sharing helper declarations without creating a standalone test binary. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Build/test signal is successful inclusion or compilation in the surrounding compiler-rt lit/CMake suite; no standalone `RUN` line is visible in this file.
