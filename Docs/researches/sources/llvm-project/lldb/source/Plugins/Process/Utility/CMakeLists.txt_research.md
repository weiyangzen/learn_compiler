# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/CMakeLists.txt

## Purpose
`CMakeLists.txt` defines the `lldbPluginProcessUtility` library. It aggregates shared process-plugin utility implementations for signals, register contexts, memory maps, history threads, inferior calls, and architecture support.

## Important APIs/data structures
The important build API is `add_lldb_library(lldbPluginProcessUtility ...)`. It sets `LLDB_PLUGIN_KIND` to `ProcessUtility`, lists many `.cpp` translation units, and declares LLVM components plus LLDB library dependencies.

## Control flow
CMake evaluates the directory property, then adds a single library target with source files and link dependencies. There is no conditional logic in this listed file; platform specificity is handled inside source files or elsewhere in the build.

## Dependencies
The target links LLVM `Support` and `TargetParser` components and LLDB libraries including `lldbBreakpoint`, `lldbCore`, `lldbExpression`, `lldbHost`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, and `lldbValueObject`.

## Integration points
This is the build integration point that makes all listed Process/Utility source files available to LLDB process plugins.

## Risks
Because many platform-specific files are compiled into one target, missing guards or undeclared dependencies can break non-host platform builds. The TODO notes that the directory and dependencies still need cleanup.

## Test/build signals
The primary signal is successful configuration and compilation of `lldbPluginProcessUtility`. Link failures identify missing dependencies; platform build bots catch accidental host-only assumptions.
