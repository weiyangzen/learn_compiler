# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/quarantine_size_mb.cpp

## Purpose
Test quarantine_size_mb (and the deprecated quarantine_size)

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `delete`, `memset`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `android-26`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with allocator quarantine sizing, allocation/deallocation diagnostics, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
6 RUN directive(s) compile or execute the test. UNSUPPORTED gates: `android-26`.

## Source Evidence
- RUN directives: 6; first directive: `%clangxx_asan  %s -o %t`
