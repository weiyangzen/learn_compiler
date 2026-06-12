# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/deep_thread_stack.cpp

## Purpose
This POSIX AddressSanitizer test exercises `deep_thread_stack.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `RunThread`, `main`. Important runtime/library calls and hooks: `free`, `new`, `delete`, `pthread_create`, `pthread_join`.

## Control Flow
Execution enters `RunThread`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread. FileCheck expects `heap-use-after-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<pthread.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `stable-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`. REQUIRES gates: `stable-runtime`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O0 %s -pthread -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `AddressSanitizer: heap-use-after-free`, `WRITE of size 4 at 0x{{.*}} thread T[[ACCESS_THREAD:[0-9]+]]`, `freed by thread T[[FREE_THREAD:[0-9]+]] here:`, `previously allocated by thread T[[ALLOC_THREAD:[0-9]+]] here:`, `Thread T[[ACCESS_THREAD]] created by T[[ACCESS_RUNNER:[0-9]+]] here:`
