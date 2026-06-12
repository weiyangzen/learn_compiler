# Research: sources/llvm-project/lldb/unittests/Thread/CMakeLists.txt

## Purpose
This CMake file defines the LLDB `ThreadTests` unit-test target and its platform-specific link dependencies.

## Important APIs/Data Structures
The target source is `ThreadTest.cpp`. On Windows, `lldbPluginPlatformWindows` and `lldbPluginProcessWindowsCommon` are added to `LLDB_WINDOWS_LIBS`.

## Control Flow
CMake conditionally appends Windows libraries, then calls `add_lldb_unittest` with common LLDB core, host, target, symbol, utility, interpreter, breakpoint, Linux platform, utility helper, and optional Windows dependencies.

## Dependencies
Dependencies include LLDB CMake testing helpers and the listed LLDB libraries/plugins.

## Integration Points
The file wires thread behavior tests into the LLDB unit-test build and ensures Linux and optional Windows platform/process plugins are available.

## Risks
Platform-specific link lists must stay aligned with code guarded by `_WIN32`. Missing plugin dependencies will surface only on affected platforms.

## Test/Build Signals
Build failures indicate missing thread-test dependencies, plugin target renames, or unhandled platform-specific link requirements.
