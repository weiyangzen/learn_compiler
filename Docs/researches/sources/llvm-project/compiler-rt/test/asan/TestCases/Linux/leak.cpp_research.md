# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/leak.cpp

## Purpose
Minimal test for LeakSanitizer+AddressSanitizer.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `printf`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `memory leaks`, `LeakSanitizer`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `leak-detection`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with LeakSanitizer behavior under ASan, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `memory leaks`, `LeakSanitizer`. REQUIRES gates: `leak-detection`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan  %s -o %t`
- Representative checks: `LeakSanitizer: detected memory leaks`
