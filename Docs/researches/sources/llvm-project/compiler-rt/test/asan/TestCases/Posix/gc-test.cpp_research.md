# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/gc-test.cpp

## Purpose
This POSIX AddressSanitizer test exercises `gc-test.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`, `fprintf`, `__asan`.

## Control Flow
Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<pthread.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `stable-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
6 RUN directive(s) compile or execute the test. FileCheck patterns assert `fake stack found`, `fake stack found`, `no fake stack`, `no fake stack`. REQUIRES gates: `stable-runtime`.

## Source Evidence
- RUN directives: 6; first directive: `%clangxx_asan %s -pthread -o %t`
- Representative checks: `fake stack found`, `fake stack found`, `no fake stack`, `no fake stack`
