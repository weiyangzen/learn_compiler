# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/fuse-lld.cpp

## Purpose
If we have LLD, see that things more or less work.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `lld-available`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with allocation/deallocation diagnostics, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`. REQUIRES gates: `lld-available`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O2 %s -o %t.exe -g -gcodeview -fuse-ld=lld -Wl,-debug`
- Representative checks: `heap-use-after-free`, `free`, `main{{.*}}fuse-lld.cpp:[[@LINE-4]]:3`, `malloc`, `main{{.*}}fuse-lld.cpp:[[@LINE-7]]:20`
