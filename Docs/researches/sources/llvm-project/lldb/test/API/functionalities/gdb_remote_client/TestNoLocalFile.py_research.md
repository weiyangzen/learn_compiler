# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestNoLocalFile.py

## Purpose
Checks that LLDB can create and launch/connect to a remote process without a local executable file.

## Important APIs and Data Structures
`MyResponder` models launch argument packet handling through `A`, target XML transfer, current-thread queries, launch success, and process info. The tests cover Python API target creation and command-driven target creation.

## Control Flow
The common helper creates a target without a backing file, connects or launches via the responder, and asserts that the target remains valid and has an inferred architecture from remote metadata.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Covers target creation from remote process description instead of local object-file inspection.

## Risks
Code paths that require a local module can reject legitimate remote-only debugging sessions.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
