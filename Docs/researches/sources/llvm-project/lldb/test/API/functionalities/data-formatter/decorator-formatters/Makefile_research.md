# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/decorator-formatters/Makefile

## Purpose
This Makefile is the build harness for the LLDB API test directory `data-formatter/decorator-formatters`. It describes which debuggee source(s), language mode, framework flags, or shared test make rules are needed so the Python API test can launch a predictable inferior.
It has 2 lines and sits beside these listed files: `Makefile, TestDecoratorFormatters.py, broken_formatter.py, formatters.py, main.cpp`.

## Important APIs and Data Structures
- Build variables: `CXX_SOURCES := main.cpp`
- Included make fragments: `include Makefile.rules`

## Control Flow
- The LLDB test harness evaluates the variables in this file, includes the shared test make rules, builds the named sources, then lets the Python test launch the resulting executable.

## Dependencies
- Uses `CXX_SOURCES := main.cpp`.
- Includes shared harness fragment `include Makefile.rules`.

## Integration Points
- Consumed by the LLDB test-suite make harness from the same directory as the companion `Test*.py` file.

## Risks
- Incorrect source variables, language flags, or missing shared make includes will cause the companion API test to fail before debugger assertions run.

## Test and Build Signals
- Build signals are the make variables and shared include lines: `CXX_SOURCES := main.cpp`; `include Makefile.rules`.
