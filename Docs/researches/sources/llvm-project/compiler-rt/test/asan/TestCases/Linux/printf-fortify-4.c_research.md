# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/printf-fortify-4.c

## Purpose
This Linux AddressSanitizer test exercises `printf-fortify-4.c` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `foo`, `main`. Important runtime/library calls and hooks: `malloc`, `vsnprintf`. Compile-time roles or feature flags: `_DSO`, `_FORTIFY_SOURCE`.

## Control Flow
Conditional compilation switches roles through `_DSO`, `_FORTIFY_SOURCE`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `foo`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdarg.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`. lit dependencies include `%clang`, `%clang_asan`, `FileCheck`, `%run`. requires `glibc-2.27`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior, expected sanitizer report classification. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-buffer-overflow`, `AddressSanitizer`. REQUIRES gates: `glibc-2.27`.

## Source Evidence
- RUN directives: 3; first directive: `%clang -fPIC -shared -O2 -D_FORTIFY_SOURCE=2 -D_DSO %s -o %t.so`
- Representative checks: `AddressSanitizer: heap-buffer-overflow`
