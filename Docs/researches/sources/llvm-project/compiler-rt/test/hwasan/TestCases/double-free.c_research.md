# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/double-free.c

## Purpose
If we instrument using calls (default on x86), free is not the top frame of the fault. With TCO the free frame can be replaced with the interceptor.

## Important APIs and Data Structures
functions `main`; runtime/library calls `__hwasan_enable_allocator_tagging`, `__hwasan_disable_allocator_tagging`, `malloc`, `free`; headers `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test allocates and frees heap objects, calls sanitizer public interfaces. The observed stderr/stdout is matched with FileCheck: FileCheck prefixes CHECK, CHECK-NOT; expected output includes ERROR:, HWAddressSanitizer.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`; FileCheck output matching.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
diagnostic text and address-format regexes must remain stable enough for FileCheck

## Test and Build Signals
RUN commands include %clang_hwasan %s -o %t && not %run %t 2>&1 | FileCheck %s; FileCheck prefixes CHECK, CHECK-NOT; expected output includes ERROR:, HWAddressSanitizer; negative executions are expected to fail under the sanitizer.
