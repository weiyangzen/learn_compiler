# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/allocator_returns_null.cpp

## Purpose
Test the behavior of malloc/calloc/realloc/new when the allocation size exceeds the HWASan allocator's max allowed one. By default (allocator_may_return_null=0) the process should crash. With allocator_may_return_null=1 the allocator should return 0 and set errno to the appropriate error code.

## Important APIs and Data Structures
functions `main`; runtime/library calls `malloc`, `calloc`, `realloc`, `free`; headers `assert.h`, `errno.h`, `limits`, `new`, `stdio.h`, `stdlib.h`, `string.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test selects behavior from command-line arguments, allocates and frees heap objects. The observed stderr/stdout is matched with FileCheck: expected output includes SUMMARY:, HWAddressSanitizer, allocation-size-too-big.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `assert.h`, `errno.h`, `limits`, `new`, `stdio.h`, `stdlib.h`, `string.h`; FileCheck output matching.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
platform gating is explicit: UNSUPPORTED: android runtime option spelling and defaults are part of the contract diagnostic text and address-format regexes must remain stable enough for FileCheck

## Test and Build Signals
RUN commands include %clangxx_hwasan -O0 %s -o %t; not %run %t malloc 2>&1 | FileCheck %s --check-prefix=CHECK-mCRASH; %env_hwasan_opts=allocator_may_return_null=0 not %run %t malloc 2>&1; | FileCheck %s --check-prefix=CHECK-mCRASH; %env_hwasan_opts=allocator_may_return_null=1 %run %t malloc 2>&1; expected output includes SUMMARY:, HWAddressSanitizer, allocation-size-too-big; negative executions are expected to fail under the sanitizer.
