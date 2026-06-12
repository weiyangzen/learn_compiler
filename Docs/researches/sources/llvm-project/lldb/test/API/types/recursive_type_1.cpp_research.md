# Research: sources/llvm-project/lldb/test/API/types/recursive_type_1.cpp

## Purpose
- Defines recursive C++ type fixtures used to verify that LLDB handles self-referential or cross-referential debug info.

## Important APIs/Data Structures
- Types: t, s.
- External/library calls observed: tp.

## Control Flow
- Control flow is intentionally small and deterministic so debugger tests can bind breakpoints or inspect known symbols.

## Dependencies
- Compiled by the adjacent LLDB test Makefile or harness using directory-local source variables.

## Integration Points
- Included or compiled by the Python type tests via `AbstractBase.GenericTester` and the directory Makefile.

## Risks
- Changing variable names, printf formatting, or breakpoint marker comments can break the Python oracle parser.

## Test and Build Signals
- Build signal is successful compilation of this source as part of its directory test target.
