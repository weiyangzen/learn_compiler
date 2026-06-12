# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/unpoison_tls.cpp

## Purpose
Test that TLS is unpoisoned on thread death.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`.

## Control Flow
Execution enters `main`. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<pthread.h>`, `<stdio.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clangxx_asan`, `%run`. requires `x86-target-arch && !android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with threading and TLS state, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. REQUIRES gates: `x86-target-arch && !android`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O0 %s -pthread -o %t && %run %t 2>&1`
