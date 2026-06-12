# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/small_quarantine_size_mb.cpp

## Purpose
This Linux AddressSanitizer test exercises `small_quarantine_size_mb.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `fprintf`, `__sanitizer`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case.

## Dependencies
C/C++ dependencies include `<cassert>`, `<sanitizer/allocator_interface.h>`, `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with global ODR violation registration, allocator quarantine sizing, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
3 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan %s -o %t`
