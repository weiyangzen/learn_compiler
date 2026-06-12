# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/ignore_free_hook.cpp

## Purpose
This POSIX AddressSanitizer test exercises `ignore_free_hook.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `__sanitizer_free_hook`, `__sanitizer_ignore_free_hook`, `allocate`, `deallocate`, `basic_hook_works`, `ignore`, `ignore_twice`, `ignore_a_lot`, `mismatch`, `ignore_mismatch`, `double_delete`, `main`. Important runtime/library calls and hooks: `malloc`, `free`, `new`, `fprintf`, `__sanitizer`. Compile-time roles or feature flags: `TEST`.

## Control Flow
Conditional compilation switches roles through `TEST`. Execution enters `__sanitizer_free_hook`, `__sanitizer_ignore_free_hook`, `allocate`, `deallocate`, `basic_hook_works`, and 7 more. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `alloc-dealloc-mismatch`, `double-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
12 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`.

## Source Evidence
- RUN directives: 12; first directive: `%clangxx_asan -O2 %s -o %t -DTEST=basic_hook_works && not %run %t \`
- Representative checks: `Free Respected`, `Free Hook`, `Free Ignored`, `Free Respected`, `Free Hook`
