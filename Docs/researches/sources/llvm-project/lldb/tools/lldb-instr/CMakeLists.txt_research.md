# Research: sources/llvm-project/lldb/tools/lldb-instr/CMakeLists.txt

## Purpose
This CMake file builds `lldb-instr`, a Clang-tooling utility for generating LLDB instrumentation macros.

## Important APIs/Data Structures
It calls `add_lldb_tool(lldb-instr Instrument.cpp ...)` and links Clang AST, Basic, Frontend, Serialization, and Tooling libraries plus LLVM Support.

## Control Flow
During build, `Instrument.cpp` is compiled into an LLDB tool target with the Clang libraries needed to parse and rewrite C++ source files.

## Dependencies
Dependencies include Clang tooling/AST/frontend libraries and LLVM Support.

## Integration Points
The produced utility operates on LLDB source/API files to insert instrumentation macros.

## Risks
The tool is tightly coupled to Clang API and LLDB source layout. Missing a Clang library dependency can manifest as link failures.

## Test/Build Signals
The primary signal is successful build of the `lldb-instr` target; functional signal is running it against an SB API implementation file and observing rewritten instrumentation macros.
