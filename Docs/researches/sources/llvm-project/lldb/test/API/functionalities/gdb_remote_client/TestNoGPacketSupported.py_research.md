# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestNoGPacketSupported.py

## Purpose
Ensures LLDB can debug a remote target whose stub does not support the aggregate `g` register packet.

## Important APIs and Data Structures
The responder supplies target XML, stop packets, per-register read/write operations, and errors for aggregate register reads/writes. The test validates register access through fallback paths.

## Control Flow
After connection, LLDB parses XML register descriptions, observes stop state, and must fetch/write individual registers rather than relying on a full `g` packet.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Exercises the register-context fallback between GDB-remote protocol capabilities and LLDB's public register commands/API.

## Risks
Assuming `g` exists would make minimal stubs unusable even when `p/P` register packets are enough.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
