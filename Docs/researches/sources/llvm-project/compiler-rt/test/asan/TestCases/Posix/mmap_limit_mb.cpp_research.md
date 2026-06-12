# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/mmap_limit_mb.cpp

## Purpose
Test the mmap_limit_mb flag. Unstable on watchOS devices under memory pressure.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `delete`, `fprintf`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `PASS`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdlib.h>`, `<stdio.h>`, `<algorithm>`, `<vector>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`. unsupported configurations are `watchos`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, virtual memory and shadow mapping, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
7 RUN directive(s) compile or execute the test. FileCheck patterns assert `total_mmaped{{.*}}mmap_limit_mb`. UNSUPPORTED gates: `watchos`. XFAIL markers: `target={{.*windows-msvc.*}}`.

## Source Evidence
- RUN directives: 7; first directive: `%clangxx_asan -O2 %s -o %t`
- Representative checks: `total_mmaped{{.*}}mmap_limit_mb`
