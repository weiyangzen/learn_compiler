# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/new_delete_mismatch_stack.cpp

## Purpose
Check that we report delete on a memory that belongs to a stack variable.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `delete`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, Linux-specific ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -g %s -o %t && %env_asan_opts=alloc_dealloc_mismatch=1 not %run %t 2>&1 | FileCheck %s`
- Representative checks: `AddressSanitizer: attempting free on address which was not malloc()-ed`, `is located in stack of thread T0 at offset`, `'a'{{.*}} <== Memory access at offset {{16|32}} is inside this variable`
