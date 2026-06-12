# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/concurrent_overflow.cpp

## Purpose
Checks that concurrent reports will not trigger false "nested bug" reports. Regression test for https://github.com/google/sanitizers/issues/858

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`.

## Control Flow
Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<pthread.h>`, `<stdlib.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior.

## Risks
Thread scheduling can expose races or timing-sensitive deadlocks; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -O0 -w %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `nested bug`, `ERROR: AddressSanitizer: stack-buffer-overflow on address`, `SUMMARY: AddressSanitizer: stack-buffer-overflow`
