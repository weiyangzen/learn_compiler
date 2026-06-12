# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/bitfield_uaf.cpp

## Purpose
This Windows AddressSanitizer test exercises `bitfield_uaf.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `make_access`, `main`. Important runtime/library calls and hooks: `malloc`, `free`.

## Control Flow
Execution enters `make_access`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<windows.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with threading and TLS state, signal/exception handling, allocation/deallocation diagnostics, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `AddressSanitizer: heap-use-after-free on address [[ADDR:0x[0-9a-f]+]]`, `READ of size {{[124]}} at [[ADDR]]`, `{{#0 .* make_access.*bitfield_uaf.cpp}}:[[@LINE-3]]`, `{{#1 .* main}}`, `[[ADDR]] is located 0 bytes inside of 4-byte region`
