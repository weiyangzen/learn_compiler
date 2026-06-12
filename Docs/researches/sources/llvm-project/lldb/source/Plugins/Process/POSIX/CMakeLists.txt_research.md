# Research: sources/llvm-project/lldb/source/Plugins/Process/POSIX/CMakeLists.txt

## Purpose
This CMake file defines LLDB's shared POSIX process support library.

## Important APIs/data structures
The key declaration is `add_lldb_library(lldbPluginProcessPOSIX ...)` with sources `CrashReason.cpp`, `NativeProcessELF.cpp`, and `ProcessPOSIXLog.cpp`.

## Control flow
CMake builds the library with LLVM `Support` and links it against `lldbPluginProcessUtility` and `lldbUtility`.

## Dependencies
The target depends on POSIX-oriented process helper sources and LLDB utility/process-utility libraries.

## Integration points
Linux, NetBSD, and other POSIX-like process plugins use this library for logging, crash reason formatting, and ELF native-process helpers.

## Risks
This is a small shared support target; changes to its source list can affect multiple platform plugins. Missing linkage can break downstream platform plugins at link time.

## Test/build signals
Build signals include successful compile/link of `lldbPluginProcessPOSIX` and downstream plugin linkage against it.
