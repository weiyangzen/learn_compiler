# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/ptrace.cpp

## Purpose
This Linux AddressSanitizer test exercises `ptrace.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `fork`, `wait`, `ptrace`, `printf`. Compile-time roles or feature flags: `ARCH_IOVEC_FOR_GETREGSET`, `POSITIVE`, `__sparc__`, `__i386__`, `__aarch64__`.

## Control Flow
Conditional compilation switches roles through `ARCH_IOVEC_FOR_GETREGSET`, `POSITIVE`, `__sparc__`, `__i386__`, `__aarch64__`. Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<sys/ptrace.h>`, `<sys/types.h>`, `<sys/user.h>`, `<sys/wait.h>`, `<unistd.h>`, `<sys/uio.h>`, `<elf.h>`, `<asm/ptrace.h>`, `<asm/ptrace.h>`, `<sys/procfs.h>`, and 1 more. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with signal/exception handling, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`. XFAIL markers: `android`, `target=mips{{.*}}`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O0 %s -o %t && %run %t`
- Representative checks: `AddressSanitizer: stack-buffer-overflow`, `{{.*ptrace.cpp:}}[[@LINE-2]]`
