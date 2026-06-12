# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/build-ids.c

## Purpose
NOSYM: 0x{{.*}} {{.*}}build-ids.c{{.*}} (BuildId: aba493998257fbdd) SYM: 0x{{.*}} in main {{.*}}build-ids.c:[[@LINE-3]]:{{[0-9]+}}.

## Important APIs and Data Structures
functions `main`; runtime/library calls `__hwasan_enable_allocator_tagging`, `malloc`; headers `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test selects behavior from command-line arguments, allocates and frees heap objects, calls sanitizer public interfaces. The observed stderr/stdout is matched with FileCheck: FileCheck prefixes CHECK, NOSYM, SYM; expected output includes ERROR:, HWAddressSanitizer, tag-mismatch.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; system/runtime headers `sanitizer/hwasan_interface.h`, `stdlib.h`; FileCheck output matching.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
diagnostic text and address-format regexes must remain stable enough for FileCheck

## Test and Build Signals
RUN commands include %clang_hwasan -Wl,--build-id=0xaba493998257fbdd %s -o %t; %env_hwasan_opts=symbolize=0 not %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK,NOSYM; not %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK,SYM; FileCheck prefixes CHECK, NOSYM, SYM; expected output includes ERROR:, HWAddressSanitizer, tag-mismatch; negative executions are expected to fail under the sanitizer.
