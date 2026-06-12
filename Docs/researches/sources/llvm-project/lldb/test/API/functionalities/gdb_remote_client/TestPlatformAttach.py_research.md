# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestPlatformAttach.py

## Purpose
Tests platform-level attach by executable name through a remote platform that launches a per-process GDB server.

## Important APIs and Data Structures
`MyPlatformResponder` implements `qLaunchGDBServer` and process-info enumeration; `MyGDBResponder` implements `vAttach`. The test uses `SBPlatform`, `SBPlatformConnectOptions`, `SBAttachInfo`, `SBTarget`, and `platform.Attach`.

## Control Flow
A platform mock server reports a GDB server port and a process named `foo`; LLDB connects to the platform, asks to attach using process plugin `wasm`, attaches to the process server, and verifies process id and plugin name.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Covers orchestration between platform connection, process discovery, GDB-server launch, and process plugin selection.

## Risks
Attach routing can accidentally ignore the requested process plugin or conflate platform and process server sockets.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
