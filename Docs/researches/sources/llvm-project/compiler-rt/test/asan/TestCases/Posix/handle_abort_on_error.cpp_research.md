# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/handle_abort_on_error.cpp

## Purpose
Regression test: this used to abort() in SIGABRT handler in an infinite loop.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`. FileCheck expects `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with signal/exception handling, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`. UNSUPPORTED gates: `ios`.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -O0 %s -o %t && %env_asan_opts=handle_abort=1,abort_on_error=1 not --crash %run %t 2>&1 | FileCheck %s`
- Representative checks: `ERROR: AddressSanitizer: ABRT`
