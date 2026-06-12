# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/read_binary_name_regtest.c

## Purpose
Regression test for https://crbug.com/502974, where ASan was unable to read the binary name because of sandbox restrictions. This test uses seccomp-BPF to restrict the readlink() system call and makes sure ASan is still able to Disable symbolizing results, since this will invoke llvm-symbolizer, which

## Important APIs/Data Structures
Primary local definitions: `corrupt`, `main`. Important runtime/library calls and hooks: `malloc`, `free`, `read`, `seccomp`, `prctl`, `fprintf`. Compile-time roles or feature flags: `__NR_readlink`.

## Control Flow
Conditional compilation switches roles through `__NR_readlink`. Execution enters `corrupt`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<errno.h>`, `<stddef.h>`, `<stdlib.h>`, `<stdio.h>`, `<sys/prctl.h>`, `<sys/syscall.h>`, `<linux/filter.h>`, `<linux/seccomp.h>`. lit dependencies include `%clang_asan`, `FileCheck`, `%run`. unsupported configurations are `android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan symbolization and log processing, signal/exception handling, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`. UNSUPPORTED gates: `android`.

## Source Evidence
- RUN directives: 1; first directive: `not ls /usr/include/linux/seccomp.h || %clang_asan %s -o %t || not env ASAN_OPTIONS=symbolize=0 %run %t 2>&1 | FileCheck %s`
- Representative checks: `AddressSanitizer`, `reading executable name failed`
