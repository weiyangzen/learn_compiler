# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/halt_on_error_suppress_equal_pcs.cpp

## Purpose
Test reports dedupication for recovery mode. Check for reports dedupication. Check that we die after reaching different reports number threshold.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`, `ERROR`.

## Dependencies
lit dependencies include `%clang_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with signal/exception handling, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
8 RUN directive(s) compile or execute the test. FileCheck patterns assert `ERROR`.

## Source Evidence
- RUN directives: 8; first directive: `%clang_asan -fsanitize-recover=address %s -o %t`
- Representative checks: `READ of size 1`, `WRITE of size 1`, `READ of size 1`, `ERROR`
