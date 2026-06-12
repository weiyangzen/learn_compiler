# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/new_array_cookie_with_new_from_class.cpp

## Purpose
Test that we do not poison the array cookie if the operator new is defined inside the class.

## Important APIs/Data Structures
Primary local definitions: `main`, `Foo`. Important runtime/library calls and hooks: `new`, `operator new`, `fprintf`.

## Control Flow
Execution enters `main`, `Foo`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case.

## Dependencies
C/C++ dependencies include `<new>`, `<stdlib.h>`, `<stdint.h>`, `<stdio.h>`, `<assert.h>`. lit dependencies include `%clangxx_asan`, `%run`. unsupported configurations are `darwin-remote`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. UNSUPPORTED gates: `darwin-remote`. XFAIL markers: `target=arm{{.*}}`.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan  %s -o %t && %run %t`
