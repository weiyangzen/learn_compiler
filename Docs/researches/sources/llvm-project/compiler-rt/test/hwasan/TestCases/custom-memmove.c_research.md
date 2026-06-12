# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/custom-memmove.c

## Purpose
Test that custom memmove implementations instrumented by HWASan do not cause false positives.

## Important APIs and Data Structures
functions `main`; runtime/library calls `__hwasan_enable_allocator_tagging`, `malloc`, `free`, `memmove`; headers `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test allocates and frees heap objects, runs memory intrinsic/interceptor calls, calls sanitizer public interfaces. The RUN lines use process exit status as the main oracle.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
the main risk is drift between compiler instrumentation, runtime diagnostics, and FileCheck expectations

## Test and Build Signals
RUN commands include %clang_hwasan %s -o %t; %run %t.
