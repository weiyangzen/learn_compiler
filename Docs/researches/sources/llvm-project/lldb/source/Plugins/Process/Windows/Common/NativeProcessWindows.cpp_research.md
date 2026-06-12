# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NativeProcessWindows.cpp

## Purpose
`NativeProcessWindows.cpp` implements LLDB's native-process protocol backend for Windows. It bridges `NativeProcessProtocol` operations to the shared `ProcessDebugger` engine and maps Windows debug events into native stop states, thread lists, breakpoints, watchpoints, and library notifications.

## Important APIs/data structures
- Constructors launch or attach through `ProcessDebugger` using a `NativeDebugDelegate`.
- `Resume`, `Halt`, `Detach`, `Kill`, `Interrupt`, memory methods, breakpoint methods, and loaded-library methods implement `NativeProcessProtocol`.
- `m_arch` stores the debuggee architecture; `m_loaded_modules` caches module file specs and load addresses; `m_pending_library_events` tracks library changes.
- `StopThread` stops all threads and records the selected thread's stop reason. `SetStopReasonForThread` fills `ThreadStopInfo`.

## Control flow
Launch/attach creates a debugger session and sets the native process ID after the initial debugger connection. `Resume` applies per-thread resume actions, resumes or single-steps threads, sets process state to running, and continues any active exception as masked. `OnDebugException` first delegates shared loader-breakpoint bookkeeping to `ProcessDebugger`, then classifies single-step, software breakpoint, hardware watchpoint, initial loader breakpoint, `__debugbreak`, and second-chance exceptions into native stop reasons and process states.

## Dependencies
The file depends on `DebuggerThread`, `ExceptionRecord`, `NativeThreadWindows`, `ProcessDebugger`, Windows Toolhelp module snapshots, LLDB native protocol classes, memory-region support, architecture metadata, and LLVM error utilities.

## Integration points
This is the common Windows implementation used by LLGS/native debugging. Its `Manager` creates instances for launch and attach. It uses `NativeThreadWindows` for thread control and register contexts, `ProcessDebugger` for process memory and session lifecycle, and `DebuggerThread` callbacks for debug-event delivery.

## Risks
`initial_stop` is a static local in `OnDebugException`, which can be risky across multiple process instances. Watchpoint classification differs by architecture and has conditional code excluding AArch64 from one path. `StopThread` exits the process with `exit(1)` if any thread stop fails, which is abrupt for a library component. Module caching depends on Toolhelp snapshots and path normalization.

## Test/build signals
Coverage should include native launch/attach through LLGS, initial stops, continue, step, software breakpoints, hardware watchpoints where supported, DLL load/unload reporting, memory read/write/allocation, detach, and kill. Cross-architecture builds must cover x86, x64, ARM, ARM64, and WoW64 selection.
