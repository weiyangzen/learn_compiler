# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/deep_call_stack.cpp

## Purpose
Check that UAR mode can handle very deep recursion. TODO(boomanaiden154): This test currently fails with the internal shell because python is not able to set RLIMIT_STACK. We should reenable this when the behavior is fixed.

## Important APIs/Data Structures
Primary local definitions: `RecursiveFunc`, `main`. Important runtime/library calls and hooks: `printf`.

## Control Flow
Execution enters `RecursiveFunc`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `system-darwin`, `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with signal/exception handling, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `[15000] ptr:`, `[07000] ptr:`, `[00000] ptr:`. UNSUPPORTED gates: `system-darwin`, `ios`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O2 %s -o %t`
- Representative checks: `[15000] ptr:`, `[07000] ptr:`, `[00000] ptr:`
