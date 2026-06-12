# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage.cpp

## Purpose
This POSIX AddressSanitizer test exercises `coverage.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `bar`, `foo`, `main`. Important runtime/library calls and hooks: `printf`, `fprintf`. Compile-time roles or feature flags: `SHARED`.

## Control Flow
Conditional compilation switches roles through `SHARED`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `bar`, `foo`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `global-buffer-overflow`, `SEGV`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<string.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`, `%sancov`. unsupported configurations are `darwin-remote`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with sanitizer coverage output, shared library and dynamic loader integration, FORTIFY and printf-family interception, POSIX ASan runtime behavior, expected sanitizer report classification. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
16 RUN directive(s) compile or execute the test. FileCheck patterns assert `main: PID: [[PID:[0-9]+]]`, `main: [[PID]].sancov: 1 PCs written`, `main-NOT: .so.[[PID]]`, `foo: PID: [[PID:[0-9]+]]`. UNSUPPORTED gates: `darwin-remote`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 16; first directive: `rm -rf %t.dir && mkdir -p %t.dir && cd %t.dir`
- Representative checks: `main: PID: [[PID:[0-9]+]]`, `main: [[PID]].sancov: 1 PCs written`, `main-NOT: .so.[[PID]]`, `foo: PID: [[PID:[0-9]+]]`, `foo: [[PID]].sancov: 2 PCs written`
