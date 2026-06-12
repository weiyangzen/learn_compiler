# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/bcmp.cpp

## Purpose
`sources/llvm-project/compiler-rt/test/hwasan/TestCases/bcmp.cpp` is a HWAddressSanitizer test/configuration file for intercepted bcmp memory comparison behavior.

## Important APIs and Data Structures
functions `main`; runtime/library calls `__hwasan_enable_allocator_tagging`, `malloc`, `free`, `memcpy`, `bcmp`; headers `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`, `string.h`, `unistd.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test selects behavior from command-line arguments, allocates and frees heap objects, runs memory intrinsic/interceptor calls, calls sanitizer public interfaces. The observed stderr/stdout is matched with FileCheck: FileCheck prefixes CHECK; expected output includes HWAddressSanitizer, tag-mismatch, use-after-free.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`, `string.h`, `unistd.h`; FileCheck output matching.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
platform gating is explicit: REQUIRES: !android diagnostic text and address-format regexes must remain stable enough for FileCheck

## Test and Build Signals
RUN commands include %clangxx_hwasan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s; FileCheck prefixes CHECK; expected output includes HWAddressSanitizer, tag-mismatch, use-after-free; negative executions are expected to fail under the sanitizer.
