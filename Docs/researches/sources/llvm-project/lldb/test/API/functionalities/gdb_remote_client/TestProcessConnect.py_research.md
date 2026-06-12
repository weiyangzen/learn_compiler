# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestProcessConnect.py

## Purpose
Tests multiple ways to connect to a GDB-remote process and verifies breakpoint state across connections.

## Important APIs and Data Structures
`MyResponder` reports one thread, accepts breakpoints, reads registers, and returns a breakpoint stop from `cont`. Tests use `gdb-remote`, `process connect`, sync/async modes, `remote-gdb-server` platform selection, and `a.yaml`.

## Control Flow
The helper creates the ELF target, connects using command variants, sets breakpoints, continues to synthetic breakpoint stops, and checks that breakpoint count resets when a new remote connection is made.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It uses the listed `a.yaml` x86_64 ELF fixture.

## Integration Points
Covers command aliases and process plugin setup for remote connections plus breakpoint bookkeeping.

## Risks
Connection mode differences can leave stale breakpoint packets or process state if cleanup is incomplete.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
