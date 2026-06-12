# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/no_asan_gen_globals.c

## Purpose
Make sure ___asan_gen_* strings do not end up in the symbol table.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `__asan`.

## Control Flow
Execution enters `main`.

## Dependencies
lit dependencies include `%clang_asan`, `FileCheck`, `nm`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `___asan_gen_`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_asan %s -o %t.exe`
- Representative checks: `___asan_gen_`
