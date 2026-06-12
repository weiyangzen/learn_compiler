# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestPlatformListProcesses.py

## Purpose
Tests `SBPlatform.GetAllProcesses` against remote process-info iteration.

## Important APIs and Data Structures
`MyPlatformResponder` returns a first process from `qfProcessInfo` and a second from `qsProcessInfo`, then terminates with an error. The test uses `SBPlatform`, `SBProcessInfoList`, and `SBProcessInfo` accessors.

## Control Flow
LLDB connects to a remote Linux platform, asks for all processes, checks list size by API and Python length, and validates ids and decoded names for both returned entries.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Connects GDB-remote process enumeration packets to the public platform process-list API.

## Risks
Iterator termination errors, hex name decoding, or list length reporting can break API consumers even when command-line listing works.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
