# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbgdbclient.py

## Purpose
This module defines base classes for LLDB tests that connect the debugger client to a mock GDB remote server. It supports both process-level gdb-remote tests and platform-server client tests.

## Important APIs/Data Structures
- `GDBRemoteTestBase` subclasses `TestBase`, sets `NO_DEBUG_INFO_TESTCASE = True`, and uses `TCPServerSocket` by default.
- `setUp()` creates `MockGDBServer` and starts the server thread.
- `tearDown()` kills the selected process if present, stops the mock server, and then runs `TestBase.tearDown()`.
- `createTarget(yaml_path)` builds an object file from YAML with `yaml2obj()` and creates an LLDB target.
- `connect(target, plugin="gdb-remote")` calls `target.ConnectRemote()` against the mock server URL and asserts success.
- `assertPacketLogReceived(packets, log=None)` verifies an ordered subsequence of received packets.
- `GDBPlatformClientTestBase` selects `remote-gdb-server`, runs `platform connect`, asserts connection, and disconnects during teardown.

## Control Flow
A test inheriting `GDBRemoteTestBase` starts with a live mock server. It typically customizes `self.server.responder`, creates a target, connects LLDB to the server, then inspects packet logs or process state. Teardown kills any process before stopping the server so the server thread can exit cleanly. Platform-client tests add an LLDB command-layer platform connection in setup before running test logic.

## Dependencies
The module imports `os`, `os.path`, `lldb`, `TestBase`, constants from `lldbtest`, and everything from `gdbclientutils`, especially `MockGDBServer`, `TCPServerSocket`, and `PacketLog`.

## Integration Points
It integrates LLDB's SB API (`SBDebugger`, `SBTarget.ConnectRemote`, `SBError`) with the mock GDB server. `createTarget()` uses the `TestBase.yaml2obj()` build helper. Other tests subclass these bases to verify client packet behavior without running a real debug server.

## Risks
The server starts in setup before tests necessarily customize the responder, so tests must assign responder behavior before connecting. `assertPacketLogReceived()` checks ordering but not consecutiveness, which is useful but may miss extra packets unless a test checks them separately. Teardown assumes `self.server` exists and started correctly.

## Test/Build Signals
Signals include successful remote connection, valid `SBProcess`, expected ordered packet log entries, and clean server shutdown. YAML-backed tests also depend on successful `yaml2obj` generation in the build directory.
