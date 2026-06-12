# Research: sources/llvm-project/lldb/unittests/API/SBCommandInterpreterTest.cpp

## Purpose
Tests public API command registration and autorepeat behavior for single-word and multiword SB commands.

## Important APIs/data structures
Defines `SBCommandInterpreterTest` fixture, `DummyCommand` implementing `SBCommandPluginInterface`, and uses `SBCommandInterpreter`, `SBCommandReturnObject`, and `SBDebugger`.

## Control flow
Each test registers commands with and without autorepeat, invokes them through `HandleCommand`, then invokes an empty command to verify either `error: no auto repeat` or replay/custom replay behavior. The multiword test also verifies a custom autorepeat command string.

## Dependencies
Depends on LLDB SB API headers, subsystem initialization, C string comparison, and gtest.

## Integration points
Integrated into `APITests` to lock public command plugin behavior visible to API clients.

## Risks
The test asserts exact output and error strings, so user-facing diagnostic text changes will require test updates. Registered command objects must outlive command execution.

## Test/build signals
Runtime signal is gtest success for command dispatch and autorepeat cases. Build signal is successful linking against `liblldb`.
