# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan_symbolize_script/plugin_wrong_frame_number_bug.cpp

## Purpose
This test case checks for an old bug when using plug-ins that caused the stack numbering to be incorrect.

## Important APIs/Data Structures
Primary local definitions: `bug`, `foo`, `do_access_impl`, `do_access`, `main`. Important runtime/library calls and hooks: `malloc`, `free`.

## Control Flow
Execution enters `bug`, `foo`, `do_access_impl`, `do_access`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`. unsupported configurations are `android`, `darwin-remote`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan symbolization and log processing, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`. UNSUPPORTED gates: `android`, `darwin-remote`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O0 -g %s -o %t`
- Representative checks: `AddressSanitizer: heap-use-after-free`, `WRITE of size`, `#0 0x{{[0-9a-fA-F]+}}`, `#1 0x{{[0-9a-fA-F]+}} in do_access`, `#2 0x{{[0-9a-fA-F]+}} in main`
