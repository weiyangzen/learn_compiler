# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/odr-violation.cpp

## Purpose
We use fast_unwind_on_malloc=0 to have full unwinding even w/o frame pointers. This setting is not on by default because it's too expensive. Note, -asan-use-private-alias=1 -asan-use-odr-indicator=1 is the default.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `printf`. Compile-time roles or feature flags: `SZ`, `BUILD_SO`.

## Control Flow
Conditional compilation switches roles through `SZ`, `BUILD_SO`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`, `ODR violation`, `PASS`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `Clang`, `fast-unwinder-works`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with global ODR violation registration, shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
25 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`. REQUIRES gates: `Clang`, `fast-unwinder-works`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 25; first directive: `mkdir -p %t.dir && cd %t.dir`
- Representative checks: `ERROR: AddressSanitizer: odr-violation`, `size=100 'foo::G' {{.*}}odr-violation.cpp:[[@LINE-2]] in {{.*}}/ODR-EXE`, `size={{4|100}} 'foo::G'`, `These globals were registered at these points:`, `{{odr-violation.cpp|ODR-EXE}}`
