# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/waitid.cpp

## Purpose
This POSIX AddressSanitizer test exercises `waitid.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `signal`, `fork`, `wait`, `waitid`.

## Control Flow
Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread. Signal or non-local-control-flow handling is part of the exercised path. FileCheck expects `stack-buffer-overflow`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<sys/wait.h>`, `<unistd.h>`, `<signal.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `darwin, aarch64`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`. UNSUPPORTED gates: `darwin, aarch64`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `stack-buffer-overflow`, `{{WRITE of size .* at 0x.* thread T0}}`, `{{in .*waitid}}`, `{{in main .*waitid.cpp:}}`, `is located in stack of thread T0 at offset`
