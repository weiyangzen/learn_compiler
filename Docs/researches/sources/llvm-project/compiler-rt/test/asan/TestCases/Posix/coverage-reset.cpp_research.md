# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage-reset.cpp

## Purpose
This POSIX AddressSanitizer test exercises `coverage-reset.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `bar1`, `bar2`, `foo1`, `foo2`, `main`. Important runtime/library calls and hooks: `printf`, `fprintf`, `__sanitizer`, `__sanitizer_cov`. Compile-time roles or feature flags: `SHARED`.

## Control Flow
Conditional compilation switches roles through `SHARED`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `bar1`, `bar2`, `foo1`, `foo2`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<sanitizer/coverage_interface.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with sanitizer coverage output, shared library and dynamic loader integration, FORTIFY and printf-family interception, POSIX ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `RESET`, `SanitizerCoverage: ./coverage-reset{{.*}}.sancov: 2 PCs written`, `SanitizerCoverage: ./libcoverage-reset.cpp{{.*}}.sancov: 2 PCs written`, `RESET`. UNSUPPORTED gates: `ios`.

## Source Evidence
- RUN directives: 4; first directive: `rm -rf %t.dir && mkdir -p %t.dir && cd %t.dir`
- Representative checks: `RESET`, `SanitizerCoverage: ./coverage-reset{{.*}}.sancov: 2 PCs written`, `SanitizerCoverage: ./libcoverage-reset.cpp{{.*}}.sancov: 2 PCs written`, `RESET`, `SanitizerCoverage: ./coverage-reset{{.*}}.sancov: 1 PCs written`
