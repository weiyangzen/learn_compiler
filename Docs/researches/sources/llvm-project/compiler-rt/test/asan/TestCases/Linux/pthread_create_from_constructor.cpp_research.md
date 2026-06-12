# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/pthread_create_from_constructor.cpp

## Purpose
Test that ASan doesn't deadlock in __interceptor_pthread_create called from dlopened shared library constructor. The deadlock happens only in shared ASan runtime with recent Glibc (2.23 fits) when __interceptor_pthread_create grabs global Glibc's GL(dl_load_lock) and waits for tls_get_addr_tail that also tries to acquire it.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `pthread_create`, `dlopen`, `fprintf`, `__interceptor`. Compile-time roles or feature flags: `BUILD_SO`.

## Control Flow
Conditional compilation switches roles through `BUILD_SO`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<pthread.h>`, `<unistd.h>`, `<dlfcn.h>`, `<stdlib.h>`, `<string>`. lit dependencies include `%clangxx_asan`, `%run`. requires `x86-target-arch`. unsupported configurations are `android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, Windows heap/Rtl allocator interception, shared library and dynamic loader integration, threading and TLS state, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. REQUIRES gates: `x86-target-arch`. UNSUPPORTED gates: `android`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -DBUILD_SO=1 -fPIC -shared %s -o %t-so.so`
