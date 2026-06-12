# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage-module-unloaded.cpp

## Purpose
Check that unloading a module doesn't break coverage dumping for remaining modules.

## Important APIs/Data Structures
Primary local definitions: `bar`, `main`. Important runtime/library calls and hooks: `dlopen`, `dlclose`, `dlsym`, `printf`, `fprintf`. Compile-time roles or feature flags: `SHARED_LIB`.

## Control Flow
Conditional compilation switches roles through `SHARED_LIB`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `bar`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<dlfcn.h>`, `<stdint.h>`, `<stdio.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with sanitizer coverage output, Windows heap/Rtl allocator interception, shared library and dynamic loader integration, FORTIFY and printf-family interception, POSIX ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
7 RUN directive(s) compile or execute the test. FileCheck patterns assert `PID: [[PID:[0-9]+]]`, `exe{{.*}}[[PID]].sancov: {{.*}}PCs written`, `dynamic{{.*}}[[PID]].sancov: {{.*}}PCs written`. UNSUPPORTED gates: `ios`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 7; first directive: `mkdir -p %t.dir && cd %t.dir`
- Representative checks: `PID: [[PID:[0-9]+]]`, `exe{{.*}}[[PID]].sancov: {{.*}}PCs written`, `dynamic{{.*}}[[PID]].sancov: {{.*}}PCs written`
