# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/coverage-basic.cpp

## Purpose
This Windows AddressSanitizer test exercises `coverage-basic.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `foo`, `bar`, `main`. Important runtime/library calls and hooks: `fputs`.

## Control Flow
Execution enters `foo`, `bar`, `main`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`, `%sancov`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with sanitizer coverage output, Windows ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `0x{{[0-9a-f]*}}`, `0x{{[0-9a-f]*}}`, `0x{{[0-9a-f]*}}`, `0x{{[0-9a-f]*}}`. XFAIL markers: `msvc`.

## Source Evidence
- RUN directives: 5; first directive: `rm -rf %t-dir`
- Representative checks: `0x{{[0-9a-f]*}}`, `0x{{[0-9a-f]*}}`, `0x{{[0-9a-f]*}}`, `0x{{[0-9a-f]*}}`
