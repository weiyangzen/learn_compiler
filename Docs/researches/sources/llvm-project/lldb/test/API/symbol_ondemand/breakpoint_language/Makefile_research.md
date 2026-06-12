# Research: sources/llvm-project/lldb/test/API/symbol_ondemand/breakpoint_language/Makefile

## Purpose
- Defines the build recipe for the LLDB API test directory `sources/llvm-project/lldb/test/API/symbol_ondemand/breakpoint_language`.
- It declares source inputs such as `C_SOURCES=c_lang.c`, `CXX_SOURCES=main.cpp cpp_lang.cpp`.

## Important APIs/Data Structures
- Make variables/data include `C_SOURCES` -> `c_lang.c`, `CXX_SOURCES` -> `main.cpp cpp_lang.cpp`.

## Control Flow
- The LLDB test build system reads these variables, includes shared rules, and builds the declared C/C++ fixture before the Python test launches or attaches to it.

## Dependencies
- Includes shared make logic: `Makefile.rules`.

## Integration Points
- Connects adjacent C/C++ fixtures to LLDB API test harness build conventions through `Makefile.rules`.

## Risks
- Incorrect source variables or missing shared make rules will prevent the associated Python tests from producing the executable they expect.

## Test and Build Signals
- A passing build produces the expected local artifact, usually `a.out`, and any explicit companion target listed in the Makefile.
