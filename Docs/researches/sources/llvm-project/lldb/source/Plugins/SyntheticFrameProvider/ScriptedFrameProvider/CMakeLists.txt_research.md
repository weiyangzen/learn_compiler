# Research: sources/llvm-project/lldb/source/Plugins/SyntheticFrameProvider/ScriptedFrameProvider/CMakeLists.txt

## Purpose
Builds the scripted synthetic frame provider plugin.

## Important APIs/data structures
Uses `add_lldb_library(lldbPluginScriptedFrameProvider PLUGIN ...)`, compiles `ScriptedFrameProvider.cpp`, links LLVM `Support`, and links LLDB `Core`, `Interpreter`, `Target`, and `Utility`.

## Control flow
The parent synthetic-frame-provider CMake file includes this directory, then the plugin library is built and made available for LLDB plugin registration.

## Dependencies
Interpreter linkage is required for script interfaces; target linkage covers stack frames, threads, and processes; utility linkage covers scripted metadata and status/error helpers.

## Integration points
Produces a plugin that can create synthetic stack frames using scripting backends.

## Risks
Missing interpreter or target linkage would break plugin creation or frame construction.

## Test/build signals
Build should produce `lldbPluginScriptedFrameProvider`. Tests should cover plugin registration and scripted provider creation through the script interpreter.
