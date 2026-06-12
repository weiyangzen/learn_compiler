# Research: sources/llvm-project/lldb/utils/lui/debuggerdriver.py

## Purpose
Runs an LLDB debugger event driver thread for the LUI and exposes helper methods for target/process/control operations.

## Important APIs/Data Structures
DebuggerDriver, threading.Thread, lldb.SBDebugger/SBListener/SBEvent APIs, event_queue, createDriver.

## Control Flow
The driver thread listens for debugger/process/breakpoint events and posts them to the UI queue. Helper methods create targets, launch/continue/interrupt processes, access selected target/process/thread, and forward command execution as needed.

## Dependencies
Depends on Python threading and lldb Python API.

## Integration Points
Bridges LLDB's asynchronous event model to the curses UI event loop implemented in cui.py.

## Risks
Threading and event-queue coordination can race with UI state. API calls must handle invalid targets/processes because the user can change debugger state asynchronously.

## Test/Build Signals
Runtime signals are SBEvents arriving in the UI queue and debugger actions reflected in LLDB process state.
