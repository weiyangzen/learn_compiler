# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/stress_dtls.c

## Purpose
Stress test dynamic TLS + dlopen + threads. Note that glibc 2.15 seems utterly broken on this test, it fails with ~17 DSOs dlopen-ed. glibc 2.19 seems fine.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`, `dlopen`, `dlsym`, `fprintf`, `snprintf`. Compile-time roles or feature flags: `SO_NAME`, `DTLS_SIZE`.

## Control Flow
Conditional compilation switches roles through `SO_NAME`, `DTLS_SIZE`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<dlfcn.h>`, `<stdio.h>`, `<stdlib.h>`, `<pthread.h>`, `<stdint.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`. requires `asan-64-bits`. unsupported configurations are `android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, LeakSanitizer behavior under ASan, Windows heap/Rtl allocator interception, shared library and dynamic loader integration, threading and TLS state, stack poisoning/unpoisoning and unwinding. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
9 RUN directive(s) compile or execute the test. FileCheck patterns assert `__tls_get_addr`, `Creating thread 0`, `__tls_get_addr`, `Creating thread 1`. REQUIRES gates: `asan-64-bits`. UNSUPPORTED gates: `android`.

## Source Evidence
- RUN directives: 9; first directive: `%clangxx_asan -x c -DSO_NAME=f0 %s -shared -o %t-f0.so -fPIC`
- Representative checks: `__tls_get_addr`, `Creating thread 0`, `__tls_get_addr`, `Creating thread 1`, `__tls_get_addr`
