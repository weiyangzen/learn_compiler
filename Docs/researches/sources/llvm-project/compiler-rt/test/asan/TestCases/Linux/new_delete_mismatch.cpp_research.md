# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/new_delete_mismatch.cpp

## Purpose
Check that we report new[] vs delete as alloc-dealloc-mismatch and not as new-delete-type-mismatch when -fsized-deallocation is enabled.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `delete`, `operator new`, `operator delete`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `alloc-dealloc-mismatch`, `new-delete-type-mismatch`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with allocation/deallocation diagnostics, Linux-specific ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `alloc-dealloc-mismatch`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -fno-sized-deallocation -g %s -o %t && %env_asan_opts=alloc_dealloc_mismatch=1 not %run %t 2>&1 | FileCheck %s`
- Representative checks: `AddressSanitizer: alloc-dealloc-mismatch (operator new [] vs operator delete) on 0x`, `is located 0 bytes inside of 10-byte region`
