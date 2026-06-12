# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/overflow-in-qsort.cpp

## Purpose
Test how well we unwind in presence of qsort in the stack (i.e. if we can unwind through a function compiled w/o frame pointers). Fast unwinder is only available on x86_64 and i386.

## Important APIs/Data Structures
Primary local definitions: `QsortCallback`, `MyQsort`, `main`. Important runtime/library calls and hooks: `printf`, `qsort`.

## Control Flow
Execution enters `QsortCallback`, `MyQsort`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `global-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`, `<stdio.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `x86-target-arch`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, unwinding through libc qsort frames, Linux-specific ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `global-buffer-overflow`, `AddressSanitizer`, `ERROR`. REQUIRES gates: `x86-target-arch`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -O2 %s -o %t`
- Representative checks: `ERROR: AddressSanitizer: global-buffer-overflow`, `#0{{.*}} in QsortCallback`, `is located 0 bytes after global variable 'global_array`, `ERROR: AddressSanitizer: global-buffer-overflow`, `#0{{.*}} in QsortCallback`
