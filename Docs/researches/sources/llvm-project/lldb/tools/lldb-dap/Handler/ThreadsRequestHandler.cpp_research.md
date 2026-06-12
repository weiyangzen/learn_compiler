# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ThreadsRequestHandler.cpp

## Purpose
This handler implements DAP `threads`, returning the threads currently known to the debuggee or a cached initial thread list immediately after launch/attach.

## Important APIs/Data Structures
- `ThreadsRequestHandler::Run` returns `ThreadsResponseBody`.
- `dap.initial_thread_list` holds initial thread data captured for early client requests.
- `GetThreads(process, dap.thread_format)` converts LLDB process threads into protocol `Thread` objects.
- `lldb::SBDebugger::StateIsStoppedState` gates live process enumeration.

## Control Flow
The handler gets the target process and starts with an empty vector. If `initial_thread_list` is populated, it returns that cached data and clears the cache so early client requests can work while the process may have resumed. Otherwise it requires a stopped process and converts the process threads. An empty result is treated as a DAP error.

## Dependencies
The file depends on `DAP.h`, protocol request definitions, `ProtocolUtils.h`, LLDB debugger/process APIs, and adapter error types.

## Integration Points
The returned thread IDs feed `stackTrace`, `pause`, `continue`, and stepping requests. The initial-thread cache bridges launch/attach event timing with clients that request threads immediately after configuration.

## Risks
Returning cached initial threads once means later callers must rely on stopped-state process enumeration. If no threads are visible during a stopped state, the handler returns an error rather than an empty list. Thread formatting depends on `dap.thread_format`.

## Test/Build Signals
Tests should cover cached initial thread return and clearing, stopped-state thread enumeration, running-process rejection, empty-thread error handling, and custom thread formatting. Build coverage requires `GetThreads` and protocol `Thread` serialization.
