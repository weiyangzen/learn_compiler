# Research: sources/llvm-project/lldb/test/API/types/unsigned_long_long.cpp

## Purpose
- Instantiates the basic-type fixture for `unsigned long long` values so LLDB can compare frame-variable or expression rendering against compiled output.

## Important APIs/Data Structures
- Macros/constants: T, T_CSTR, T_VALUE_1, T_VALUE_2, T_VALUE_3, T_VALUE_4, T_PRINTF_FORMAT.

## Control Flow
- Control flow is intentionally small and deterministic so debugger tests can bind breakpoints or inspect known symbols.

## Dependencies
- Includes: basic_type.cpp.
- Compiled by the adjacent LLDB test Makefile or harness using directory-local source variables.

## Integration Points
- Included or compiled by the Python type tests via `AbstractBase.GenericTester` and the directory Makefile.

## Risks
- Changing variable names, printf formatting, or breakpoint marker comments can break the Python oracle parser.

## Test and Build Signals
- Build signal is successful compilation of this source as part of its directory test target.
