# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestRestartBug.py

## Purpose
Guards a restart/interrupt regression in remote process control.

## Important APIs and Data Structures
`MyResponder` accepts breakpoints, handles interrupt, and returns stop state from continue. The test uses the `a.yaml` target and process control commands/API.

## Control Flow
LLDB connects to the fixture-backed target, sets a breakpoint, continues or interrupts as needed by the regression scenario, and verifies that restarting does not leave the process plugin wedged.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It uses the listed `a.yaml` fixture.

## Integration Points
Covers process state transitions in the GDB-remote plugin around continue, interrupt, and restart-like flows.

## Risks
Async stop handling can race with restart cleanup, causing lost stops or stale process state.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
