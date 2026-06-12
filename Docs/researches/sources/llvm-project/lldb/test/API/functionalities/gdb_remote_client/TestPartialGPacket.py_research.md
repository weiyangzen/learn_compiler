# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestPartialGPacket.py

## Purpose
Checks that LLDB tolerates partial aggregate `g` packets and uses XML register metadata to fill or ignore missing register data safely.

## Important APIs and Data Structures
The responder serves target XML, individual register reads, partial aggregate registers, stop packets, and thread-selection hooks.

## Control Flow
LLDB connects, parses the register layout, receives a register blob shorter than the full XML-described context, and validates register reporting without corrupting unavailable values.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Exercises GDB-remote register parsing at the boundary between XML layout and binary register packet size.

## Risks
Incorrect length handling can shift later registers, expose stale data, or reject usable stubs.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
