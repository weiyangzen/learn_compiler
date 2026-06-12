# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/interception_readdir_r_test.cpp

## Purpose
This Linux AddressSanitizer test exercises `interception_readdir_r_test.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `read`, `memset`, `fprintf`, `fputs`. Compile-time roles or feature flags: `TEMP_DIR`, `_FILE_OFFSET_BITS`.

## Control Flow
Conditional compilation switches roles through `TEMP_DIR`, `_FILE_OFFSET_BITS`. Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `stack-buffer-overflow`.

## Dependencies
C/C++ dependencies include `<dirent.h>`, `<memory.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, signal/exception handling, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
10 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 10; first directive: `rm -rf %t-dir`
- Representative checks: `test1: reading the {{.*}} directory...`, `stack-buffer-overflow`, `read {{.*}} entries`, `test2: reading the {{.*}} directory...`, `stack-buffer-overflow`
