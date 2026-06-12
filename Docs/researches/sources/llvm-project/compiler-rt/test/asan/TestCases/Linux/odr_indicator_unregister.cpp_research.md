# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/odr_indicator_unregister.cpp

## Purpose
Test that captures the current behavior of indicator-based ASan ODR checker when globals get unregistered.

## Important APIs/Data Structures
Primary local definitions: `dlclose_or_die`, `main`. Important runtime/library calls and hooks: `dlopen`, `dlclose`, `printf`. Compile-time roles or feature flags: `SHARED_LIB`, `SIZE`.

## Control Flow
Conditional compilation switches roles through `SHARED_LIB`, `SIZE`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `dlclose_or_die`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`, `Success`, `ERROR`.

## Dependencies
C/C++ dependencies include `<cstdlib>`, `<dlfcn.h>`, `<stdio.h>`, `<string>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with global ODR violation registration, Windows heap/Rtl allocator interception, shared library and dynamic loader integration, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`. UNSUPPORTED gates: `android`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -g -O0 -DSHARED_LIB -DSIZE=1 %s -fPIC -shared -o %t-so-1.so`
- Representative checks: `Added Global[[MAIN_G:[^\s]+]] size=1/32 name=foo::G {{.*}}`, `Added Global[[SO1_G:[^\s]+]] size=1/32 name=foo::G {{.*}}`, `ERROR: AddressSanitizer: odr-violation`, `Removed Global[[SO1_G]] size=1/32 name=foo::G {{.*}}`, `Added Global[[SO2_G:[^\s]+]] size=2/32 name=foo::G {{.*}}`
