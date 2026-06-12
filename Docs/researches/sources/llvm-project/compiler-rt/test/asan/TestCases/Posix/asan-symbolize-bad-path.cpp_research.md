# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan-symbolize-bad-path.cpp

## Purpose
Test that asan_symbolize does not hang when provided with an non-existing path. Note: can't check for "0xabcdabcd in ?? ??:0" since DarwinSymbolizer will print the file even if it doesn't exist.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`.

## Dependencies
lit dependencies include `FileCheck`, `%clangxx_asan`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan symbolization and log processing, POSIX ASan runtime behavior.

## Risks
Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `#0 0xabcdabcd`, `#0 0xabcdabcd`.

## Source Evidence
- RUN directives: 3; first directive: `echo '#0 0xabcdabcd (%t/bad/path+0x1234)' | %asan_symbolize | FileCheck %s -check-prefix CHECK-BAD-FILE`
- Representative checks: `#0 0xabcdabcd`, `#0 0xabcdabcd`
