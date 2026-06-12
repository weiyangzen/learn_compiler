# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/illegal_instruction.cpp

## Purpose
msvc doesn't have a __builtin_trap equivalent Test the error output from an illegal instruction.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`. FileCheck expects `illegal instruction`, `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with signal/exception handling, Windows ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`. XFAIL markers: `msvc`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `before ud2a`, `ERROR: AddressSanitizer: illegal-instruction on unknown address [[ADDR:0x[^ ]*]]`, `(pc [[ADDR]] {{.*}})`, `#0 {{.*}} in main {{.*}}illegal_instruction.cpp:{{.*}}`
