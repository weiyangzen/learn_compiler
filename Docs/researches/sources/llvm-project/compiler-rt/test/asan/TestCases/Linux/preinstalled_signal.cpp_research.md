# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/preinstalled_signal.cpp

## Purpose
This way of setting LD_PRELOAD does not work with Android test runner. Issue #109573: Cannot use syscall(__NR_rt_sigaction) on Linux/sparc64.

## Important APIs/Data Structures
Primary local definitions: `SigHandler`, `SigAction`, `InternalSigaction`, `Init`, `ExpectUserHandler`, `main`, `KernelSigaction`. Important runtime/library calls and hooks: `signal`, `raise`, `printf`. Compile-time roles or feature flags: `__mips__`, `__x86_64__`, `TEST_INSTALL_SIG_HANDLER`, `TEST_INSTALL_SIG_ACTION`.

## Control Flow
Conditional compilation switches roles through `__mips__`, `__x86_64__`, `TEST_INSTALL_SIG_HANDLER`, `TEST_INSTALL_SIG_ACTION`. Execution enters `SigHandler`, `SigAction`, `InternalSigaction`, `Init`, `ExpectUserHandler`, and 2 more. Signal or non-local-control-flow handling is part of the exercised path. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `SEGV`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<signal.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sys/syscall.h>`, `<unistd.h>`. lit dependencies include `%clangxx`, `FileCheck`, `%run`. requires `asan-dynamic-runtime`, `!android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with shared library and dynamic loader integration, signal/exception handling, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior. The test also covers preload/shared-runtime attachment rather than only compiler-inserted linkage.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
11 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`. REQUIRES gates: `asan-dynamic-runtime`, `!android`. XFAIL markers: `target={{sparc.*-.*-linux.*}}`.

## Source Evidence
- RUN directives: 11; first directive: `%clangxx -std=c++11 %s -o %t`
- Representative checks: `TestSig`, `AddressSanitizer:DEADLYSIGNAL`, `AddressSanitizer:DEADLYSIGNAL`, `TestSigHandler`, `AddressSanitizer:DEADLYSIGNAL`
