# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Breakpad/CMakeLists.txt

## Purpose
This CMake file builds LLDB's Breakpad object-file plugin and Breakpad record parser support.

## Important APIs/data structures
It defines `lldbPluginObjectFileBreakpad` as a plugin library from `BreakpadRecords.cpp` and `ObjectFileBreakpad.cpp`.

## Control flow
CMake compiles record parsing and object-file integration together, linking them as an object-file plugin under the parent `ObjectFile` plugin kind.

## Dependencies
The target links LLVM `Support` and `TargetParser`, plus LLDB `Core`, `Host`, `Symbol`, and `Utility`.

## Integration points
The resulting plugin registers `breakpad` with LLDB's object-file plugin manager and supports module-spec discovery for Breakpad symbol files.

## Risks
Breakpad parsing depends on LLVM target parser for OS/architecture mapping. Missing `lldbUtility` would affect UUID and data extraction support.

## Test/build signals
Build success produces the Breakpad plugin. Tests should load Breakpad symbol files and validate module UUID, architecture, synthetic sections, and symbol-file handoff.
