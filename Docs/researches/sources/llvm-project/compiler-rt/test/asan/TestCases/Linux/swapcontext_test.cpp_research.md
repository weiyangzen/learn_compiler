# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/swapcontext_test.cpp

## Purpose
Check that ASan plays well with easy cases of makecontext/swapcontext. This test is too sublte to try on non-x86 arch for now. Android and musl do not support swapcontext.

## Important APIs/Data Structures
Primary local definitions: `Throw`, `ThrowAndCatch`, `Child`, `Run`, `Poll`, `DoRunPoll`, `RunPoll`, `main`. Important runtime/library calls and hooks: `new`, `delete`, `printf`, `__asan`.

## Control Flow
Execution enters `Throw`, `ThrowAndCatch`, `Child`, `Run`, `Poll`, and 3 more. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<memory.h>`, `<stdio.h>`, `<ucontext.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `%run`. requires `x86-target-arch && glibc-2.27`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. REQUIRES gates: `x86-target-arch && glibc-2.27`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O0 %s -o %t && %run %t`
