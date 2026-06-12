# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestqOffsets.py

## Purpose
Tests application of the GDB-remote `qOffsets` relocation packet for an AArch64 remote target.

## Important APIs and Data Structures
`Responder.qOffsets` returns relocation offsets. The test uses `qOffsets.yaml`, `platform select remote-linux`, target creation, and connection assertions.

## Control Flow
LLDB loads the AArch64 ELF fixture, connects to a responder that reports offsets, and verifies that section/module addresses reflect the remote relocation information.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It uses the listed `qOffsets.yaml` fixture.

## Integration Points
Covers qOffsets packet parsing and module load-address adjustment.

## Risks
Offset application must match architecture and section layout; double-applying or ignoring offsets breaks symbolication.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
