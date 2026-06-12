# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/invalid-pointer-pairs-threads.cpp

## Purpose
pthread barriers are not available on OS X

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`.

## Control Flow
Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread. FileCheck expects `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<pthread.h>`, `<stdlib.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `darwin`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. UNSUPPORTED gates: `darwin`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -O0 %s -pthread -o %t -mllvm -asan-detect-invalid-pointer-pair`
