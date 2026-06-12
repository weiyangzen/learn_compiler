# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/delay_dbghelp.cpp

## Purpose
Build an executable with ASan, then extract the DLLs that it depends on. Make sure the binary doesn't depend on dbghelp directly. Make sure any clang_rt DLLs it depends on don't depend on dbghelp.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`.

## Dependencies
lit dependencies include `%clang_cl_asan`, `sed`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
6 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 6; first directive: `%clang_cl_asan %s %Fe%t.exe`
