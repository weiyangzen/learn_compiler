# Research: sources/llvm-project/lldb/source/Plugins/Platform/FreeBSD/CMakeLists.txt

## Purpose
This CMake file builds LLDB's FreeBSD platform plugin.

## Important APIs/data structures
The file defines `lldbPluginPlatformFreeBSD` with `add_lldb_library(... PLUGIN ...)`, using `PlatformFreeBSD.cpp` as its source. It links LLVM `TargetParser` and LLDB libraries `lldbBreakpoint`, `lldbCore`, `lldbHost`, `lldbTarget`, and `lldbPluginPlatformPOSIX`.

## Control flow
During CMake configuration, this file contributes one plugin target. The target compiles the FreeBSD implementation and links it against POSIX platform support plus LLDB core libraries.

## Dependencies
The FreeBSD implementation derives from `PlatformPOSIX`, uses target triple parsing, and builds siginfo types through LLDB/Clang type infrastructure. The CMake link list directly covers the POSIX and core platform pieces visible in the implementation.

## Integration points
The parent platform CMake file includes this directory with `add_subdirectory(FreeBSD)`. The produced plugin registers `remote-freebsd` through `PlatformFreeBSD::Initialize`.

## Risks
Missing `TargetParser` can break triple/host target parsing dependencies. Missing POSIX linkage would break the class hierarchy. New implementation dependencies must be reflected here or link failures will surface later.

## Test/build signals
Successful construction of `lldbPluginPlatformFreeBSD` is the primary build signal. Runtime smoke tests should confirm `remote-freebsd` plugin registration and forced creation.
