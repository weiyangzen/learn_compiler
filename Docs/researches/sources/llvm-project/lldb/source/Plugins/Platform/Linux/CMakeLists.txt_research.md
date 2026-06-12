# Research: sources/llvm-project/lldb/source/Plugins/Platform/Linux/CMakeLists.txt

## Purpose
This CMake file builds LLDB's Linux platform plugin.

## Important APIs/data structures
It defines `lldbPluginPlatformLinux` as a plugin library with `PlatformLinux.cpp` as the source. Link libraries include `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbTarget`, and `lldbPluginPlatformPOSIX`.

## Control flow
CMake creates the plugin target, compiles `PlatformLinux.cpp`, and links it against POSIX platform support and LLDB core components. The target is included by the parent platform CMake file through `add_subdirectory(Linux)`.

## Dependencies
The Linux implementation derives from `PlatformPOSIX`, registers with the plugin manager, creates breakpoints and stop info, uses host and target services, and relies on interpreter/target components for platform behavior.

## Integration points
The resulting plugin registers `remote-linux`. Android links against this plugin because `PlatformAndroid` derives from `PlatformLinux`.

## Risks
Because Android depends on Linux platform support, breaking this target can also break the Android plugin. Link library changes must track implementation dependencies such as signal stop-info construction and Clang type-system usage.

## Test/build signals
The primary signal is successful build of `lldbPluginPlatformLinux`. Downstream build health is also reflected by Android plugin linkage. Runtime checks should confirm `remote-linux` registration and platform selection for Linux triples.
