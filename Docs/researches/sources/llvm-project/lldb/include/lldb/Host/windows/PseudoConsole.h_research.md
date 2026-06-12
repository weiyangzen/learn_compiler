# Research: sources/llvm-project/lldb/include/lldb/Host/windows/PseudoConsole.h

## Purpose
Declares the Windows pseudo-console abstraction used to back terminal-like process I/O.

## Important APIs and Data Structures
`PseudoConsole` owns ConPTY or anonymous-pipe handles, exposes `Mode`, creates overlapped pipe pairs, opens ConPTY or anonymous pipes, closes console/pipes, reports connectivity, returns parent/child stdio handles, and exposes mutex/condition-variable/stopping state for I/O coordination.

## Control Flow
Launch code opens a ConPTY or pipe mode, passes child-side handles to `CreateProcessW`, uses parent-side handles through a connection, and closes child handles after launch. Shutdown sets the stopping flag, closes handles, and wakes waiting readers.

## Dependencies
Depends on LLVM `Error`, Windows `HANDLE`/`HPCON` concepts, atomics, mutexes, condition variables, and strings.

## Integration Points
Integrated with `ProcessLauncherWindows`, `ConnectionConPTY`, and Windows stdio redirection.

## Risks
Handle lifetime and shutdown coordination are the main risks. ConPTY availability varies by Windows version, and leaving child pipe handles open prevents EOF.

## Test/Build Signals
Signals include Windows ConPTY launch tests, interactive command tests, and fallback pipe-mode tests.
