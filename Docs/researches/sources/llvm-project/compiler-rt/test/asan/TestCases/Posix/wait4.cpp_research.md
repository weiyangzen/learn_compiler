# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/wait4.cpp

## Purpose
This POSIX AddressSanitizer test exercises `wait4.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `fork`, `wait`, `wait4`. Compile-time roles or feature flags: `__ANDROID__`, `WAIT4`, `WAIT4_RUSAGE`.

## Control Flow
Conditional compilation switches roles through `__ANDROID__`, `WAIT4`, `WAIT4_RUSAGE`. Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread. FileCheck expects `stack-buffer-overflow`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<sys/wait.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `darwin`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`. UNSUPPORTED gates: `darwin`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -DWAIT4 -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `stack-buffer-overflow`, `{{WRITE of size .* at 0x.* thread T0}}`, `{{in .*wait}}`, `{{in main .*wait4.cpp:}}`, `is located in stack of thread T0 at offset`
