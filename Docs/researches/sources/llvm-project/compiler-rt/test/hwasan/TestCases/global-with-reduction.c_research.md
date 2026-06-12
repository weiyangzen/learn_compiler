# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/global-with-reduction.c

## Purpose
Test with and without optimizations, with and without PIC, since different backend passes run depending on these flags.

## Important APIs and Data Structures
functions `main`, `f`; headers `stdlib.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test selects behavior from command-line arguments. The observed stderr/stdout is matched with FileCheck: FileCheck prefixes CHECK, CHECK-NOT, LNOSYM, LNOSYM-NEXT, LSYM, RNOSYM, RNOSYM-NEXT, RSYM.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `stdlib.h`; FileCheck output matching.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
platform gating is explicit: REQUIRES: pointer-tagging diagnostic text and address-format regexes must remain stable enough for FileCheck

## Test and Build Signals
RUN commands include %clang_hwasan %s -o %t; %run %t 0; not %run %t 1 2>&1 | FileCheck --check-prefixes=CHECK,RSYM %s; not %env_hwasan_opts=symbolize=0 %run %t 1 2>&1 | FileCheck --check-prefixes=CHECK,RNOSYM %s; not %run %t -1 2>&1 | FileCheck --check-prefixes=CHECK,LSYM %s; FileCheck prefixes CHECK, CHECK-NOT, LNOSYM, LNOSYM-NEXT, LSYM, RNOSYM, RNOSYM-NEXT, RSYM; negative executions are expected to fail under the sanitizer.
