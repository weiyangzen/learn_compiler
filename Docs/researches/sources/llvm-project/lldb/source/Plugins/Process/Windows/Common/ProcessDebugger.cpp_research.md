# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/ProcessDebugger.cpp

## Purpose
`ProcessDebugger.cpp` implements shared Windows process-debugging services used by both local and native process implementations. It manages debugger sessions, initial loader-breakpoint synchronization, process teardown, halt, memory access, allocation, and default debug-event handling.

## Important APIs/data structures
- `LaunchProcess`, `AttachProcess`, `DetachProcess`, `DestroyProcess`, and `HaltProcess` manage the `DebuggerThread` lifecycle.
- `WaitForDebuggerConnection` blocks on `ProcessWindowsData::m_initial_stop_event`.
- `ReadMemory`, `WriteMemory`, `AllocateMemory`, `DeallocateMemory`, and `GetMemoryRegionInfo` wrap `ReadProcessMemory`, `WriteProcessMemory`, `VirtualAllocEx`, `VirtualFreeEx`, and `VirtualQueryEx`.
- Helper functions translate LLDB permissions to Win32 page protections and decode page readability, writability, and executability.
- Default `OnDebugException` detects the initial loader breakpoint and signals session startup.

## Control flow
Launch validates the working directory and debug flag, creates session data and a `DebuggerThread`, starts asynchronous launch, then waits for the initial stop. Attach creates similar session data, starts asynchronous attach, and also waits. Destroy and detach copy the debugger thread under lock, release the lock to avoid callback deadlocks, stop debugging, and clear session data. Memory operations take `m_mutex`, fetch the debugged process handle, and call the relevant Win32 API.

## Dependencies
The file depends on `DebuggerThread`, `ExceptionRecord`, `ProcessDebugger.h`, Windows memory/debug APIs, LLDB file system and process metadata, memory-region classes, logging, and LLVM error handling.

## Integration points
`NativeProcessWindows` inherits this class and overrides several event handlers after calling shared logic. The local `ProcessWindows` path also uses the same lifecycle and memory primitives. `DebuggerThread` calls back into these methods through delegate adapters.

## Risks
Lock ordering is intentionally narrow around `StopDebugging`; expanding those locked regions could deadlock with debugger-thread callbacks. Initial-stop handling assumes loader breakpoint semantics and special WOW64 breakpoint code. Memory reads retry to region end on failure, which may hide partial-read behavior but improves robustness across inaccessible page boundaries. Allocation maps all executable requests to `PAGE_EXECUTE_READWRITE`.

## Test/build signals
Tests should cover invalid working directories, launch without debug flag, successful launch/attach initial stops, premature process exit before initial stop, halt, detach, destroy, memory region queries, memory read/write across page boundaries, and allocation/deallocation permissions.
