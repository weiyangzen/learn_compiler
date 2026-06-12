# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/DebuggerThread.cpp

## Purpose
`DebuggerThread.cpp` implements LLDB's Windows debug-event pump. It launches or attaches to a target on a secondary thread, waits for Win32 debug events, translates those events into `IDebugDelegate` callbacks, and coordinates exception continuation with the rest of the process plugin.

## Important APIs/data structures
- `DebuggerThread::DebugLaunch` and `DebugAttach` start the background debugger thread with `ThreadLauncher`.
- `DebugLoop` repeatedly calls `WaitForDebugEventEx` when available, otherwise `WaitForDebugEvent`, and resumes events with `ContinueDebugEvent`.
- `m_active_exception` stores the current `ExceptionRecord`; `m_exception_pred` blocks the debug loop until the delegate or client chooses an `ExceptionResult`.
- `m_debugging_ended_event`, `m_pid_to_detach`, `m_is_shutting_down`, and `m_detached` coordinate shutdown, termination, and detach.
- DLL path helpers resolve `LOAD_DLL_DEBUG_INFO` paths through `GetFinalPathNameByHandleW`, mapped-file fallbacks, image-name memory reads, and base-address lookup.

## Control flow
Launch uses `ProcessLauncherWindows::LaunchProcess`, then enters `DebugLoop` if creation succeeds. Attach calls `DebugActiveProcess`, then enters the same loop. Each debug event is dispatched to a `Handle*Event` method; most handlers notify the delegate and return a Win32 continuation status. Exceptions are special: `HandleExceptionEvent` records the exception, calls `OnDebugException`, then waits until the result is no longer `BreakInDebugger`. `StopDebugging` flips shutdown state, optionally terminates the process, continues any pending exception, and for detach injects a break with `DebugBreakProcess` so the debugger thread can call `DebugActiveProcessStop`.

## Dependencies
This file depends on Win32 debugging APIs, process/thread handles, PSAPI module queries, LLDB host wrappers (`HostProcess`, `HostThread`, `ProcessLauncherWindows`, `AutoHandle`), `ExceptionRecord`, `IDebugDelegate`, logging, and LLVM UTF conversion utilities.

## Integration points
`DebuggerThread` is owned by `ProcessDebugger` session data. It reports lifecycle, thread, DLL, exception, RIP, and error events through an `IDebugDelegate`, which can be a `LocalDebugDelegate` for `ProcessWindows` or `NativeDebugDelegate` for `NativeProcessWindows`. The active exception is later resumed by `NativeProcessWindows::Resume` through `ContinueAsyncException`.

## Risks
Shutdown ordering is delicate: continuing exceptions before termination or detaching with a breakpoint still queued can crash the target. DLL path resolution has multiple fallbacks and may fail for unusual mappings, zero-length files, long paths, or inaccessible remote strings. `WaitForDebugEventEx` is loaded dynamically, so Unicode debug-string behavior depends on OS support. `m_detached` is not atomic, but it is only mutated by the debug loop after detach orchestration.

## Test/build signals
This code is Windows-only and should be exercised by LLDB process launch, attach, detach, terminate, DLL load/unload, breakpoint, single-step, and debug-string tests. Build signals include availability of `WaitForDebugEventEx` at runtime rather than link time, correct inclusion of PSAPI and Win32 headers, and successful plugin builds across native Windows architectures and WoW64.
