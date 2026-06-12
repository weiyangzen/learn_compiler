# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/exported-tagged-global.c

## Purpose
This test relies on aarch64 option thus it fails for risc-v.

## Important APIs and Data Structures
functions `main`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test selects behavior from command-line arguments. The RUN lines use process exit status as the main oracle.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
platform gating is explicit: REQUIRES: aarch64-target-arch || riscv64-target-arch; XFAIL: riscv64-target-arch

## Test and Build Signals
RUN commands include %clang_hwasan %s -o %t; %run %t; %clang_hwasan -O1 %s -o %t; %clang_hwasan -O1 -mllvm --aarch64-enable-global-isel-at-O=1 %s -o %t.
