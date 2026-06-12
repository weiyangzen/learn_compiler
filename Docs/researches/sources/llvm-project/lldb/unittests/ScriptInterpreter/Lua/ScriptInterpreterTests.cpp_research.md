# Research: sources/llvm-project/lldb/unittests/ScriptInterpreter/Lua/ScriptInterpreterTests.cpp

## Purpose
This file tests one-line command execution through the full `ScriptInterpreterLua` wrapper.

## Important APIs/Data Structures
The fixture initializes `FileSystem`, `HostInfo`, `platform_linux::PlatformLinux`, sets a synthetic host platform with `ArchSpec("powerpc64-pc-linux")`, and uses `Debugger::CreateInstance`, `ScriptInterpreterLua`, and `CommandReturnObject`.

## Control Flow
Setup initializes host subsystems and installs a Linux host platform. The test creates a debugger, constructs a Lua script interpreter, runs valid one-line Lua assignment, then runs invalid syntax and checks the command result error prefix. Teardown terminates the platform and host subsystems.

## Dependencies
Dependencies include Linux platform plugin, Lua script interpreter plugin, debugger core, host filesystem and host info, command result handling, target platform APIs, and GoogleTest.

## Integration Points
This is a higher-level integration test for Lua scripting through LLDB's debugger/script interpreter interface rather than raw `LuaState`.

## Risks
The test depends on global subsystem initialization order and platform state. It covers one-line evaluation only and does not test multiline scripts, LLDB API bindings, or callback behavior.

## Test/Build Signals
Passing tests signal that `ScriptInterpreterLua::ExecuteOneLine` accepts valid Lua and reports invalid Lua through `CommandReturnObject`.
