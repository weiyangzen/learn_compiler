# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/start-deactivated.cpp

## Purpose
Test for ASAN_OPTIONS=start_deactivated=1 mode. Main executable is uninstrumented, but linked to ASan runtime. The shared library is instrumented.

## Important APIs/Data Structures
Primary local definitions: `test_malloc_shadow`, `main`, `do_another_bad_thing`. Important runtime/library calls and hooks: `malloc`, `free`, `new`, `dlopen`, `dlsym`, `printf`, `fprintf`, `__asan`. Compile-time roles or feature flags: `SHARED_LIB`.

## Control Flow
Conditional compilation switches roles through `SHARED_LIB`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `test_malloc_shadow`, `main`, `do_another_bad_thing`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `heap-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<dlfcn.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`, `<string>`, `"sanitizer/asan_interface.h"`, `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `%clangxx`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocator quarantine sizing, Windows heap/Rtl allocator interception, shared library and dynamic loader integration, signal/exception handling, allocation/deallocation diagnostics, FORTIFY and printf-family interception. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
13 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-buffer-overflow`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 13; first directive: `%clangxx_asan -O0 -DSHARED_LIB %s -std=c++11 -fPIC -shared -o %t-so.so`
- Representative checks: `WARNING: AddressSanitizer failed to allocate 0xfff{{.*}} bytes`, `AddressSanitizer: heap-buffer-overflow`, `READ of size 1`, `{{#0 .* in do_another_bad_thing}}`, `is located 5 bytes after 100-byte region`
