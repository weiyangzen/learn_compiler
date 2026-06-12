# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/sysobjs.py

## Purpose
This file wraps dbgeng's `IDebugSystemObjects4` interface for process and thread enumeration and selection.

## Important APIs/Data Structures
`DebugSystemObjects4IID`, `IDebugSystemObjects4`, and `IDebugSystemObjects4Vtbl` define the ctypes COM interface. `SysObjects` exposes methods to get counts, enumerate process/thread engine IDs and OS IDs, set current process/thread IDs, and print current process/thread lists.

## Control Flow
Wrapper methods call vtable functions, use reusable `c_ulong` buffers, and validate HRESULTs with `aborter`. `set_current_thread(pid, tid)` maps OS process/thread IDs to dbgeng engine IDs, then sets the current process and thread.

## Dependencies
It depends on `ctypes`, `functools.partial`, and local `utils`.

## Integration Points
`client.Client` constructs `SysObjects`. The current listed slice does not show heavy use elsewhere, but it is available for dbgeng state control and thread selection.

## Risks
Several vtable methods used by wrapper methods, such as `GetCurrentProcessId` and `GetCurrentThreadHandle`, are declared as `c_void_p` in the vtable, so calling them would be unsafe unless signatures are corrected. Thread/process lookup raises generic exceptions on misses.

## Test/Build Signals
Signals are successful enumeration of process and thread IDs and successful current-thread selection in a live dbgeng session.
