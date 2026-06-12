# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestStopPCs.py

## Purpose
Verifies that stop packets containing per-thread PCs are applied to the correct threads.

## Important APIs and Data Structures
The responder returns halt and thread-stop info packets plus target XML. The test examines thread PCs after connection/stop.

## Control Flow
LLDB receives stop replies with `thread-pcs` style information, fetches individual thread stop info, and checks that each thread's program counter matches the packet data.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Connects GDB-remote stop-reply extensions to LLDB thread register state.

## Risks
Misordered thread PC lists can corrupt stack selection and breakpoint location display.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
