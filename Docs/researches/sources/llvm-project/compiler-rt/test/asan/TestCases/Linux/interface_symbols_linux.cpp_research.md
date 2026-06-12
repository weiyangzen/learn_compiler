# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/interface_symbols_linux.cpp

## Purpose
Check the presence of interface symbols in compiled file. If you're changing this file, please also change ../Darwin/interface_symbols_darwin.cpp in "initialized data section".

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `__asan`, `__sanitizer`.

## Control Flow
Execution enters `main`.

## Dependencies
lit dependencies include `%clangxx`, `sed`, `%clangxx_asan`, `nm`. requires `x86-target-arch,asan-static-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with sanitizer coverage output, stack poisoning/unpoisoning and unwinding, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
29 RUN directive(s) compile or execute the test. REQUIRES gates: `x86-target-arch,asan-static-runtime`.

## Source Evidence
- RUN directives: 29; first directive: `%clangxx -x c++-header -o - -E %p/../../../../lib/asan/asan_interface.inc  \`
