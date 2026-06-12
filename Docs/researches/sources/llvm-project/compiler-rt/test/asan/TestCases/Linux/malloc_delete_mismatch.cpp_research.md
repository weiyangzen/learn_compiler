# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/malloc_delete_mismatch.cpp

## Purpose
Check that we detect malloc/delete mismatch only if the appropriate flag is set. Find error and provide malloc context. No error here.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `delete`, `operator delete`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `alloc-dealloc-mismatch`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `stable-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `alloc-dealloc-mismatch`, `AddressSanitizer`, `ERROR`. REQUIRES gates: `stable-runtime`.

## Source Evidence
- RUN directives: 5; first directive: `%clangxx_asan -g %s -o %t 2>&1`
- Representative checks: `ERROR: AddressSanitizer: alloc-dealloc-mismatch (malloc vs operator delete) on 0x`, `#0{{.*}}operator delete`, `#{{.*}}main`, `is located 0 bytes inside of 10-byte region`, `allocated by thread T0 here:`
