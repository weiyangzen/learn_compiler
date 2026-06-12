# Research: sources/llvm-project/lldb/source/Plugins/Platform/NetBSD/CMakeLists.txt

## Purpose
Builds the LLDB NetBSD platform plugin.

## Important APIs/data structures
Declares `lldbPluginPlatformNetBSD` as a plugin library from `PlatformNetBSD.cpp`.

## Control flow
CMake invokes `add_lldb_library(... PLUGIN ...)` and links the plugin against breakpoint, core, host, and target LLDB libraries.

## Dependencies
Depends on LLDB CMake infrastructure and libraries `lldbBreakpoint`, `lldbCore`, `lldbHost`, and `lldbTarget`.

## Integration points
Produces the loadable/static plugin that registers `remote-netbsd` and the NetBSD host platform on NetBSD builds.

## Risks
Missing `lldbPluginPlatformPOSIX` linkage is not explicit here; the target relies on broader build graph behavior for POSIX base symbols.

## Test/build signals
Build validation is successful creation of `lldbPluginPlatformNetBSD` and symbol resolution for `PlatformNetBSD`.
