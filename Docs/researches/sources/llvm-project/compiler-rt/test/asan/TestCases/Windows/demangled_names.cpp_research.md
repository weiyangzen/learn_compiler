# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/demangled_names.cpp

## Purpose
This test makes sure ASan symbolizes stack traces the way they are typically symbolized on Windows.

## Important APIs/Data Structures
Primary local definitions: `bar`, `spam`, `baz`, `main`, `A`. Important runtime/library calls and hooks: `malloc`, `free`.

## Control Flow
Execution enters `bar`, `spam`, `baz`, `main`, `A`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<malloc.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with ASan symbolization and log processing, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `AddressSanitizer: heap-use-after-free on address [[ADDR:0x[0-9a-f]+]]`, `foo::bar<42>{{.*}}demangled_names.cpp`, `foo::spam{{.*}}demangled_names.cpp`
