# Research: sources/llvm-project/lldb/source/Plugins/Platform/gdb-server/CMakeLists.txt

## Purpose
Builds the remote gdb-server platform plugin as `lldbPluginPlatformGDB`.

## Important APIs/data structures
`add_lldb_library(... PLUGIN ...)`, `PlatformRemoteGDBServer.cpp`, and link dependencies on core LLDB libraries and gdb-remote process support.

## Control flow
CMake declares one plugin source and links it against breakpoint, core, host, target, process utility, and gdb-remote libraries.

## Dependencies
Depends on LLDB's CMake plugin macros and the listed LLDB libraries.

## Integration points
Places the platform plugin into LLDB's plugin build so `remote-gdb-server` can be registered and used by platform selection.

## Risks
Missing `lldbPluginProcessGDBRemote` or utility dependencies will surface as link failures; omitting `PLUGIN` changes registration and load behavior.

## Test/build signals
Successful configuration and link of `lldbPluginPlatformGDB` are the main build signals.
