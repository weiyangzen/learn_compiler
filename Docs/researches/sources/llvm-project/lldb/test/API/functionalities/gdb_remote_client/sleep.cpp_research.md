# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/sleep.cpp

## Purpose
Minimal C++ program that sleeps long enough for platform kill tests to manage a live host process.

## Important APIs and Data Structures
Provides a compiled executable with a simple timed wait; no LLDB-specific API is inside the source.

## Control Flow
`TestPlatformKill.py` builds this file, spawns it as a host subprocess, then tests host-platform kill behavior separately from a fake remote process with the same pid.

## Dependencies
Depends on the LLDB test build system and standard C++ runtime sleep facilities.

## Integration Points
Supplies the real host process needed to verify host/remote platform kill separation.

## Risks
If the program exits too quickly, the test cannot reliably distinguish host kill from natural process exit.

## Test and Build Signals
The dependent test passes when the host subprocess dies after host kill and the remote mock only receives `k` on `SBProcess.Kill()`.
