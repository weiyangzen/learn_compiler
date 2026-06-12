# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestNoWatchpointSupportInfo.py

## Purpose
Verifies breakpoint behavior when the remote stub does not advertise watchpoint support information.

## Important APIs and Data Structures
The responder returns stop/thread packets, accepts breakpoints, and provides target XML. The test inspects target state and breakpoint handling after connection.

## Control Flow
LLDB connects, parses the minimal register definition, sets a breakpoint, and checks that lack of explicit watchpoint support does not block normal breakpoint operation.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Tests separation between watchpoint capability discovery and ordinary software/hardware breakpoint handling in the GDB-remote plugin.

## Risks
Treating missing watchpoint packets as a broader debug-support failure would regress simple remote stubs.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
