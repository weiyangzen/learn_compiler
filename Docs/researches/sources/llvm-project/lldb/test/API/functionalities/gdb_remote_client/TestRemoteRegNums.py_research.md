# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestRemoteRegNums.py

## Purpose
Checks that remote register numbers from target XML map correctly to LLDB register reads and writes.

## Important APIs and Data Structures
The responder supplies target XML and per-register read/write packets, while aggregate register operations are available for comparison. The test exercises register commands/API paths.

## Control Flow
After parsing XML, LLDB requests registers by their remote numbers, writes values back, and verifies the expected packets and register values are used.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Covers register-number translation between XML descriptions, GDB-remote packet ids, and LLDB's logical register set.

## Risks
Remote numbering mistakes can read or modify the wrong architectural register.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
