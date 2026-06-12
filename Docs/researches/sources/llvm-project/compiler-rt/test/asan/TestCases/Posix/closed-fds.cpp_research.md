# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/closed-fds.cpp

## Purpose
Check that when the program closed its std(in|out|err), running the external symbolizer still works.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `fprintf`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`. unsupported configurations are `android`, `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan symbolization and log processing, threading and TLS state, allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`, `ERROR`. UNSUPPORTED gates: `android`, `ios`.

## Source Evidence
- RUN directives: 4; first directive: `rm -f %t.log.*`
- Representative checks: `{{.*ERROR: AddressSanitizer: heap-use-after-free on address}}`, `{{0x.* at pc 0x.* bp 0x.* sp 0x.*}}`, `{{WRITE of size 1 at 0x.* thread T0}}`, `{{    #0 0x.* in main .*closed-fds.cpp:}}[[@LINE-4]]`
