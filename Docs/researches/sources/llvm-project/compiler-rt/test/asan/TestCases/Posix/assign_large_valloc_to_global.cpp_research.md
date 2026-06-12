# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/assign_large_valloc_to_global.cpp

## Purpose
Make sure we don't report a leak nor hang.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `posix_memalign`.

## Control Flow
Execution enters `main`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with LeakSanitizer behavior under ASan, signal/exception handling, allocation/deallocation diagnostics, POSIX ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
1 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -O3 %s -o %t && %run %t`
