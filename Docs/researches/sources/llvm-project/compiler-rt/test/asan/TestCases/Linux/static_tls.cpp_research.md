# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/static_tls.cpp

## Purpose
Regression test: __tls_get_addr interceptor must recognize static TLS. binutils 2.26 has a change that causes this test to fail on powerpc64. / We call __tls_get_addr early in GetTls to work around an issue for glibc<2.25, / so we don't get a log for f().

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `fprintf`. Compile-time roles or feature flags: `SHARED`.

## Control Flow
Conditional compilation switches roles through `SHARED`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `asan-64-bits`, `glibc-2.27`. unsupported configurations are `target=powerpc64{{.*}}`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, shared library and dynamic loader integration, threading and TLS state, signal/exception handling, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `before`, `__tls_get_addr: static tls`, `after`. REQUIRES gates: `asan-64-bits`, `glibc-2.27`. UNSUPPORTED gates: `target=powerpc64{{.*}}`. XFAIL markers: `target=aarch64{{.*}}`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -DSHARED %s -shared -o %t-so.so -fPIC`
- Representative checks: `before`, `__tls_get_addr: static tls`, `after`
