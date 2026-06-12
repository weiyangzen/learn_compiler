# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/shared-lib-test.cpp

## Purpose
This POSIX AddressSanitizer test exercises `shared-lib-test.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`, `inc`, `inc2`. Important runtime/library calls and hooks: `dlopen`, `dlsym`, `printf`. Compile-time roles or feature flags: `SHARED_LIB`.

## Control Flow
Conditional compilation switches roles through `SHARED_LIB`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`, `inc`, `inc2`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `global-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<dlfcn.h>`, `<stdio.h>`, `<string.h>`, `<string>`, `<stdio.h>`, `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with Windows heap/Rtl allocator interception, shared library and dynamic loader integration, threading and TLS state, FORTIFY and printf-family interception, POSIX ASan runtime behavior, expected sanitizer report classification. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
8 RUN directive(s) compile or execute the test. FileCheck patterns assert `global-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Source Evidence
- RUN directives: 8; first directive: `%clangxx_asan -O0 -DSHARED_LIB %s -fPIC -shared -o %t-so.so`
- Representative checks: `{{.*ERROR: AddressSanitizer: global-buffer-overflow}}`, `{{READ of size 4 at 0x.* thread T0}}`, `{{    #0 0x.*}}`, `{{    #1 0x.* in main .*shared-lib-test.cpp:}}[[@LINE-4]]`
