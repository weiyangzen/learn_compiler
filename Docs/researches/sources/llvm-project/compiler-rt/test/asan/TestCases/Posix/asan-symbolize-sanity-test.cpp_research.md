# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan-symbolize-sanity-test.cpp

## Purpose
Check that asan_symbolize.py script works (for binaries, ASan RTL and shared object files.

## Important APIs/Data Structures
Primary local definitions: `main`, `inc`, `inc2`. Important runtime/library calls and hooks: `malloc`, `dlopen`, `dlsym`, `printf`, `__interceptor`. Compile-time roles or feature flags: `SHARED_LIB`.

## Control Flow
Conditional compilation switches roles through `SHARED_LIB`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`, `inc`, `inc2`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `heap-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<dlfcn.h>`, `<stdio.h>`, `<stdlib.h>`, `<string>`, `<stdio.h>`, `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `stable-runtime`. unsupported configurations are `darwin-remote`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan/libc interceptor dispatch, ASan symbolization and log processing, Windows heap/Rtl allocator interception, shared library and dynamic loader integration, threading and TLS state, allocation/deallocation diagnostics. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-buffer-overflow`, `AddressSanitizer`, `ERROR`. REQUIRES gates: `stable-runtime`. UNSUPPORTED gates: `darwin-remote`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -O0 -DSHARED_LIB %s -fPIC -shared -o %t-so.so`
- Representative checks: `ERROR: AddressSanitizer: heap-buffer-overflow`, `READ of size 4 at 0x{{.*}}`, `#0 {{.*}} in inc2 {{.*}}asan-symbolize-sanity-test.cpp:[[@LINE+21]]`, `#1 {{.*}} in main {{.*}}asan-symbolize-sanity-test.cpp:[[@LINE-4]]`, `allocated by thread T{{.*}} here:`
