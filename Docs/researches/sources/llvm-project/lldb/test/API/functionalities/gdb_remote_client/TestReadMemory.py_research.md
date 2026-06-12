# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestReadMemory.py

## Purpose
Verifies remote memory reads using the binary `x` packet and fallback to the textual `m` packet.

## Important APIs and Data Structures
Inline responders implement `qSupported`, `x`, and `readMemory` in different combinations. Tests call LLDB memory reads and compare returned bytes.

## Control Flow
One case advertises `x` support with a prefixed response, one returns bare binary data, and one forces LLDB to fall back to `m` when `x` fails.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Covers the GDB-remote memory-read packet preference and compatibility fallback path.

## Risks
Binary packet framing and error handling are easy to confuse; a bad fallback can make memory reads fail on older stubs.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
