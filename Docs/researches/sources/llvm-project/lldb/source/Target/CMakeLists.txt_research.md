# Research: sources/llvm-project/lldb/source/Target/CMakeLists.txt

## Purpose
Defines the `lldbTarget` library build target and generated target-property artifacts for LLDB's Target layer.

## Important APIs/data structures
The file invokes `lldb_tablegen` for `TargetProperties.inc`, `TargetPropertiesEnum.inc`, and `TargetProperties.json` from `TargetProperties.td`. `add_lldb_library(lldbTarget ...)` enumerates Target-layer implementation files and link dependencies.

## Control flow
CMake first creates tablegen targets, then declares `lldbTarget` with sources, additional header directories, LLVM link components (`Support`, `MC`), and LLDB libraries. `add_dependencies` ensures generated property headers exist before compiling consumers such as `Language.cpp`.

## Dependencies
Links against `lldbBreakpoint`, `lldbCore`, `lldbExpression`, `lldbHost`, `lldbInterpreter`, `lldbSymbol`, `lldbUtility`, `lldbValueObject`, and `lldbPluginProcessUtility`.

## Integration points
This is the build aggregation point for all Target source files in this work item, plus process/thread/stack/thread-plan infrastructure not otherwise researched here.

## Risks
Adding or removing a Target source without updating this list can break builds or omit behavior from the library. Generated property headers are required by files that include `TargetProperties.inc`.

## Test/build signals
Primary signal is configuring and building `lldbTarget`. Tablegen dependency failures or missing link libraries surface as compile/link errors.
