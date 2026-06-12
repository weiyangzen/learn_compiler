# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/check-interface.cpp

## Purpose
Utilizes all flavors of __hwasan_load/store interface functions to verify that the instrumentation and the interface provided by HWASan do match. In case of a discrepancy, this test fails to link.

## Important APIs and Data Structures
functions `main`; runtime/library calls `__hwasan_load`; macros `F`; headers `sanitizer/hwasan_interface.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test calls sanitizer public interfaces. The RUN lines use process exit status as the main oracle.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `sanitizer/hwasan_interface.h`.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
the main risk is drift between compiler instrumentation, runtime diagnostics, and FileCheck expectations

## Test and Build Signals
RUN commands include %clangxx_hwasan -mllvm -hwasan-instrument-with-calls=1 -O0 %s -o %t; %clangxx_hwasan -mllvm -hwasan-instrument-with-calls=1 -O0 %s -o %t -fsanitize-recover=hwaddress.
