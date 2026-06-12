# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/longjmp.cpp

## Purpose
tests on Windows.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `longjmp`, `setjmp`, `fprintf`, `__asan`, `__asan_address_is_poisoned`.

## Control Flow
Execution enters `main`. Signal or non-local-control-flow handling is part of the exercised path.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<setjmp.h>`, `<stdio.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Kernel, signal, process, or sandbox behavior can make failures environment-sensitive.

## Test/Build Signals
1 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -O %s -o %t && %run %t`
