# Research: sources/llvm-project/lldb/source/Commands/CMakeLists.txt

## Purpose
This CMake file defines generated command-option support and builds the `lldbCommands` library from LLDB command implementations.

## Important APIs/Data Structures
It calls `lldb_tablegen` to generate `CommandOptions.inc` from `Options.td` with target `LLDBOptionsGen`. It then calls `add_lldb_library(lldbCommands NO_PLUGIN_DEPENDENCIES ...)` with command sources, LLVM support components, LLDB library dependencies, and Clang frontend/serialization libraries.

## Control Flow
CMake first defines the tablegen target. It creates `lldbCommands` from the explicit source list, links it against breakpoint, core, formatter, expression, host, interpreter, symbol, target, utility, value-object, and version libraries, and adds an explicit dependency from `lldbCommands` to `LLDBOptionsGen`.

## Dependencies
The command library depends on `lldbBreakpoint`, `lldbCore`, `lldbDataFormatters`, `lldbExpression`, `lldbHost`, `lldbInterpreter`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, `lldbValueObject`, `lldbVersion`, LLVM `Support`, and Clang `clangFrontend`/`clangSerialization`.

## Integration Points
This target provides the built-in LLDB command implementations, including `CommandCompletions.cpp` and `CommandObjectApropos.cpp` in this work item. It is consumed by interpreter/debugger initialization paths that install commands.

## Risks
The explicit source list can drift from command files. Generated option headers must be available before compilation. Link dependencies are broad because command implementations touch many subsystems; removing one may produce delayed link errors.

## Test/Build Signals
Successful generation of `LLDBOptionsGen` and compilation/linking of `lldbCommands` are the main build signals. Runtime command tests validate that this library's objects are registered and functional.
