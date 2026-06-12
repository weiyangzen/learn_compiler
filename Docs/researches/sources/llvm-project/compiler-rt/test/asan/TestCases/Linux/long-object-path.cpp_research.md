# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/long-object-path.cpp

## Purpose
This Linux AddressSanitizer test exercises `long-object-path.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`.

## Dependencies
lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with signal/exception handling, allocation/deallocation diagnostics, Linux-specific ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
3 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 3; first directive: `mkdir -p %t.dir/a-long-directory-name-to-test-allocations-for-exceptions-in-_dl_lookup_symbol_x-since-glibc-2.27`
