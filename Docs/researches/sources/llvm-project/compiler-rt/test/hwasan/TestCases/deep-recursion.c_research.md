# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/deep-recursion.c

## Purpose
Run the same tests as above, but using the __hwasan_add_frame_record libcall. The output should be the exact same.

## Important APIs and Data Structures
functions `main`, `USE`; runtime/library calls `__hwasan_tag_pointer`; headers `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test calls sanitizer public interfaces. The observed stderr/stdout is matched with FileCheck: FileCheck prefixes D1, D1-NOT, D2, D2-NOT, D3, D3-NOT, D5, D5-NOT, DEFAULT, DEFAULT-NOT.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`; FileCheck output matching.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
platform gating is explicit: XFAIL: target=x86_64{{.*}}

## Test and Build Signals
RUN commands include %clang_hwasan -O1 %s -o %t; %env_hwasan_opts=stack_history_size=1 not %run %t 2>&1 | FileCheck %s --check-prefix=D1; %env_hwasan_opts=stack_history_size=2 not %run %t 2>&1 | FileCheck %s --check-prefix=D2; %env_hwasan_opts=stack_history_size=3 not %run %t 2>&1 | FileCheck %s --check-prefix=D3; %env_hwasan_opts=stack_history_size=5 not %run %t 2>&1 | FileCheck %s --check-prefix=D5; FileCheck prefixes D1, D1-NOT, D2, D2-NOT, D3, D3-NOT, D5, D5-NOT, DEFAULT, DEFAULT-NOT; negative executions are expected to fail under the sanitizer.
