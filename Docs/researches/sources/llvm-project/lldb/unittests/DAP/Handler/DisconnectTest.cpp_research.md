# Research: sources/llvm-project/lldb/unittests/DAP/Handler/DisconnectTest.cpp

## Purpose
This test validates `DisconnectRequestHandler` behavior, including terminated-event emission and optional terminate-command execution. It protects the DAP shutdown path visible to clients.

## Important APIs/data structures
The file uses `DisconnectRequestHandler`, `DAPTestBase`, `protocol::Event` matchers, `Output` matchers, LLDB `SBDebugger`/target/process state, and `dap->configuration.terminateCommands`.

## Control flow
`DisconnectTriggersTerminated` runs the handler with no arguments, expects success, and verifies a `terminated` event is sent through the transport. The non-Linux test creates a debugger, checks X86 target support, loads the YAML-backed core, installs terminate commands, runs disconnect, and expects command output plus a terminated event.

## Dependencies
The test depends on DAP handler and protocol headers, the shared test harness, LLDB SB APIs, LLVM error matchers, gtest, and gmock. The terminate-command test depends on `linux-x86_64.out.yaml` and `linux-x86_64.core.yaml`.

## Integration points
Disconnect integrates request handling, LLDB process/target state, configured command execution, console output events, and final DAP lifecycle notification.

## Risks
The terminate-command coverage is disabled on Linux because it is flaky there, so Linux builders do not protect that path. Output ordering is sensitive to command interpreter behavior and async event flushing.

## Test/build signals
Passing tests show the handler emits `terminated` and, where enabled, runs terminate commands. Failures point to shutdown sequencing, command execution, output event formatting, or platform-specific debugger behavior.
