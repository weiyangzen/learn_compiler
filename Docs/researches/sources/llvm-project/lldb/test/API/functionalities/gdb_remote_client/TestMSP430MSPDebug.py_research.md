# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestMSP430MSPDebug.py

## Purpose
Tests LLDB's MSP430 remote debugging behavior against packets modeled after MSPDebug.

## Important APIs and Data Structures
`MyResponder` returns `PacketSize`, acknowledges breakpoints, yields staged stop packets, continues by producing the next stop, and serves program/stack memory. The test uses `msp430.yaml`, breakpoints by symbol, thread state, frame variables, and stepping/continuation checks.

## Control Flow
LLDB loads the MSP430 ELF fixture, connects to the responder, validates a single stopped thread, sets and resolves a breakpoint on `func`, continues through synthetic stop packets, and checks stack/register-driven debug behavior.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It depends on the listed `msp430.yaml` object fixture and requires the MSP430 LLVM target.

## Integration Points
Exercises MSP430 architecture support, GDB-remote stop packet decoding, breakpoint resolution from DWARF/symbol data, and remote memory reads.

## Risks
MSP430's 16-bit architecture and MSPDebug packet quirks make endian, register-width, and PC interpretation errors likely if protocol handling changes.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
