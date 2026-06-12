# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/calloc_uaf.cpp

## Purpose
This Windows AddressSanitizer test exercises `calloc_uaf.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `calloc`, `free`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<malloc.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with threading and TLS state, allocation/deallocation diagnostics, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `AddressSanitizer: heap-use-after-free on address [[ADDR:0x[0-9a-f]+]]`, `WRITE of size 4 at [[ADDR]] thread T0`, `{{#0 .* main .*calloc_uaf.cpp}}:[[@LINE-3]]`, `[[ADDR]] is located 0 bytes inside of 168-byte region`, `freed by thread T0 here:`
