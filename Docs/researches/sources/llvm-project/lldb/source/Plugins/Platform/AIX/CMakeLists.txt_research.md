# Research: sources/llvm-project/lldb/source/Plugins/Platform/AIX/CMakeLists.txt

## Purpose
This CMake file builds the AIX platform plugin as an LLDB plugin library.

## Important APIs/data structures
The central build API is `add_lldb_library(lldbPluginPlatformAIX PLUGIN ...)`. It lists `PlatformAIX.cpp` as the source and links LLDB libraries needed by the implementation: `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbTarget`, and `lldbPluginPlatformPOSIX`. It also adds a private compile definition, `-D_ALL_SOURCE`.

## Control flow
During CMake configuration, this file contributes one plugin target. Compilation builds `PlatformAIX.cpp`; linking pulls in LLDB core, host, interpreter, target, breakpoint, and POSIX platform functionality. The compile definition is attached after target creation.

## Dependencies
The target depends on the POSIX platform plugin and common LLDB components used by `PlatformAIX.cpp` and `PlatformAIX.h`. `_ALL_SOURCE` is important for AIX headers because it exposes extended platform definitions.

## Integration points
The target is included by `sources/llvm-project/lldb/source/Plugins/Platform/CMakeLists.txt` via `add_subdirectory(AIX)`. At runtime, the resulting plugin provides the `remote-AIX` platform registered by `PlatformAIX::Initialize`.

## Risks
If `_ALL_SOURCE` is removed, AIX system declarations or constants may be hidden by platform headers. Missing `lldbPluginPlatformPOSIX` would break inheritance from `PlatformPOSIX`. Link library drift can surface as unresolved symbols if `PlatformAIX.cpp` grows new dependencies.

## Test/build signals
The direct build signal is successful construction of `lldbPluginPlatformAIX`. AIX-host builds should also validate the host platform registration path, while cross-host builds should at least compile the remote plugin and confirm no host-only AIX headers are required without guards.
