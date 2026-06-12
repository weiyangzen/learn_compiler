# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestMultiprocess.py

## Purpose
Covers multiprocess thread identifiers in GDB-remote thread-list and stop packets.

## Important APIs and Data Structures
Inline responders implement `qfThreadInfo` with `pPID.TID` thread ids and, in one case, `cont` with a process-qualified stop thread. Assertions inspect `SBProcess.id`, thread ids, and stop reasons.

## Control Flow
One test filters a mixed-process thread list to the selected process. The other continues execution and ensures only the stopped process-qualified thread receives the signal stop reason.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`.

## Integration Points
Validates LLDB's parsing of multiprocess remote ids and propagation into `SBProcess`/`SBThread` state.

## Risks
Dropping the process prefix could import threads from another process or mark the wrong thread stopped.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
