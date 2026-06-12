# Research: sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library/Makefile

## Purpose
- Defines the build recipe for the LLDB API test directory `sources/llvm-project/lldb/test/API/symbol_ondemand/shared_library`.
- It declares source inputs such as `DYLIB_NAME=foo`, `DYLIB_C_SOURCES=foo.c`, `C_SOURCES=shared.c`.

## Important APIs/Data Structures
- Make variables/data include `DYLIB_NAME` -> `foo`, `DYLIB_C_SOURCES` -> `foo.c`, `C_SOURCES` -> `shared.c`.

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
