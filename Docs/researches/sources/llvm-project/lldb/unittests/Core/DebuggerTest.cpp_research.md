# Research: sources/llvm-project/lldb/unittests/Core/DebuggerTest.cpp

## Purpose
Tests selected `Debugger` settings and selected-execution-context behavior when no target is selected.

## Important APIs/data structures
Uses `Debugger`, `FormatEntity::Entry`, `ExecutionContextRef`, `ExecutionContext`, dummy target access, and MacOSX platform setup.

## Control flow
Fixture initializes FileSystem, HostInfo, PlatformMacOSX, debugger global state, and a remote macOS host platform. Tests create a debugger, set color and status-line format, and verify selected execution context either adopts the dummy target or returns no target depending on the flag.

## Dependencies
Depends on debugger/core headers, platform plugins, host/file subsystems, test utility initialization guard, and gtest.

## Integration points
Integrated into `LLDBCoreTests` to protect debugger configuration and dummy target fallback semantics.

## Risks
Global initialization and platform state are shared-sensitive, so teardown must stay balanced. The tests do not cover behavior when real targets exist.

## Test/build signals
Runtime signal is gtest pass for settings and dummy-target adoption. Build requires MacOSX platform plugin linkage from Core CMake.
