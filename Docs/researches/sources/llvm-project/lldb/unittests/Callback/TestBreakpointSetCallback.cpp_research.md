# Research: sources/llvm-project/lldb/unittests/Callback/TestBreakpointSetCallback.cpp

## Purpose
Tests that a breakpoint callback receives the expected baton, callback context, breakpoint id, location id, and target.

## Important APIs/data structures
Defines `BreakpointSetCallbackTest`, static `CheckCallbackArgs`, global `baton_value`, and uses `Breakpoint::SetCallback`, `InvokeCallback`, `StoppointCallbackContext`, `ExecutionContext`, and debugger/platform setup APIs.

## Control flow
The fixture initializes debugger subsystems once. The test sets a remote macOS host platform, creates a debugger and target, creates an address breakpoint, installs a lambda callback capturing the target, constructs a stop-point callback context, and invokes the callback manually.

## Dependencies
Depends on MacOSX platform plugins, `Debugger`, `Progress`, filesystem/host subsystems, breakpoint and execution context headers, and gtest.

## Integration points
Integrated into `LLDBCallbackTests` and covers callback plumbing below the SB API layer.

## Risks
Expected breakpoint and location ids are hard-coded. The callback is invoked directly rather than through real process stop handling, so it verifies argument propagation but not full stop-event integration.

## Test/build signals
Runtime signal is gtest pass with all callback argument expectations met. Build requires platform and breakpoint libraries.
