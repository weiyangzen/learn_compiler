# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestPlatformKill.py

## Purpose
Ensures killing a host process with the same pid as a remote process does not accidentally send a remote kill, and that remote process kill still works.

## Important APIs and Data Structures
The responder implements `qC` with the host process pid and `k` to record remote kill. The test uses `spawnSubprocess`, `SBPlatform('host').Kill`, `connect`, and `SBProcess.Kill`.

## Control Flow
The test builds `sleep.cpp`, spawns it locally, connects a fake remote process with the same pid, kills the host process through the host platform, verifies no remote `k` packet was sent, then kills the remote process and verifies the packet.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It uses the listed `sleep.cpp` support program.

## Integration Points
Covers platform identity separation between host and remote process management.

## Risks
PID-only routing is unsafe when host and remote platforms are both active; this test guards that boundary.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
