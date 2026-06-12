# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/print_memory_profile_test.cpp

## Purpose
Printing memory profiling only works in the configuration where we can detect leaks.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `__sanitizer`, `__sanitizer_print_memory_profile`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case.

## Dependencies
C/C++ dependencies include `<sanitizer/common_interface_defs.h>`, `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `leak-detection`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with LeakSanitizer behavior under ASan, allocation/deallocation diagnostics, Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `Live Heap Allocations: {{.*}}; showing top 100% (at most 10 unique contexts)`, `2227000 byte(s) ({{.*}}%) in 17 allocation(s)`, `672000 byte(s) ({{.*}}%) in 28 allocation(s)`, `Live Heap Allocations: {{.*}}; showing top 100% (at most 1 unique contexts)`. REQUIRES gates: `leak-detection`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan %s -o %t`
- Representative checks: `Live Heap Allocations: {{.*}}; showing top 100% (at most 10 unique contexts)`, `2227000 byte(s) ({{.*}}%) in 17 allocation(s)`, `672000 byte(s) ({{.*}}%) in 28 allocation(s)`, `Live Heap Allocations: {{.*}}; showing top 100% (at most 1 unique contexts)`, `2227000 byte(s) ({{.*}}%) in 17 allocation(s)`
