# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestRegDefinitionInParts.py

## Purpose
Tests target XML register definitions delivered in multiple chunks or parts.

## Important APIs and Data Structures
The responder implements chunked `qXferRead`, register reads, aggregate register reads, stop/thread packets, and thread-suffix capability hooks.

## Control Flow
LLDB requests target XML with offsets and lengths, reconstructs the complete XML, creates the register context, and validates target/register output.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Covers the streaming semantics of `qXfer:features:read` and XML parser state across partial transfers.

## Risks
Offset handling bugs can silently truncate XML, especially around tag boundaries.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
