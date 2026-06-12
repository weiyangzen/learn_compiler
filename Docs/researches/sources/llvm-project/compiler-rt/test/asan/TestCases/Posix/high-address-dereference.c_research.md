# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/high-address-dereference.c

## Purpose
On x86_64, the kernel does not provide the faulting address for dereferences of addresses greater than the 48-bit hardware addressable range, i.e., `siginfo.si_addr` is zero in ASan's SEGV signal handler. This test checks that ASan does not misrepresent such cases as "NULL dereferences".

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `signal`, `read`.

## Control Flow
Execution enters `main`. Signal or non-local-control-flow handling is part of the exercised path. FileCheck expects `SEGV`.

## Dependencies
C/C++ dependencies include `<stdint.h>`, `<stdlib.h>`. lit dependencies include `%clang_asan`, `FileCheck`, `%run`. requires `x86_64-target-arch`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with signal/exception handling, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
6 RUN directive(s) compile or execute the test. REQUIRES gates: `x86_64-target-arch`.

## Source Evidence
- RUN directives: 6; first directive: `%clang_asan %s -o %t`
