# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/lto-constmerge-odr.cpp

## Purpose
/ Instrumented globals are added to llvm.compiler.used, so LTO will not const / merge them (which will cause spurious ODR violation).

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`. FileCheck expects `ODR violation`.

## Dependencies
lit dependencies include `%clangxx_asan`, `%run`. requires `lld-available, lto`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with global ODR violation registration, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. REQUIRES gates: `lld-available, lto`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O3 -fuse-ld=lld -flto %s -o %t`
