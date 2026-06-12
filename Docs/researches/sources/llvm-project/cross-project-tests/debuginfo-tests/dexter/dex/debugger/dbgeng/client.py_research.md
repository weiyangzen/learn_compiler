# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/debugger/dbgeng/client.py

## Purpose
This file wraps the dbgeng `IDebugClient7` COM interface and constructs the companion Control, SystemObjects, and Symbols interfaces needed by Dexter's dbgeng backend.

## Important APIs/Data Structures
`DebugAttach` contains attach flags. `DEBUG_CREATE_PROCESS_OPTIONS` mirrors process creation options. `IDebugClient7` and `IDebugClient7Vtbl` define ctypes COM layout. `Client` owns the debug client and exposes `Control`, `SysObjects`, and `Symbols` wrappers.

## Control Flow
`Client.__init__()` loads `DbgEng`, calls `DebugCreate`, then uses `QueryInterface` to obtain `IDebugControl7`, `IDebugSystemObjects4`, and `IDebugSymbols5`. Methods attach to a process, detach, terminate, or create-and-attach to a process with `DEBUG_ONLY_THIS_PROCESS`.

## Dependencies
It depends on `ctypes`, `enum`, `functools.partial`, local `utils`, and local `control`, `symbols`, and `sysobjs` wrappers.

## Integration Points
`setup.setup_everything` constructs a `Client` and configures it for a Dexter run. `dbgeng.DbgEng` stores the returned client and calls its `Control`, `Symbols`, and process lifecycle methods.

## Risks
Command line encoding is ASCII-only. COM signatures must match dbgeng exactly. The code assumes Windows `DbgEng` is loadable and that requested interfaces are available.

## Test/Build Signals
Signals are successful `DebugCreate`, successful `QueryInterface` calls, and successful `CreateProcessAndAttach2` or `TerminateProcesses` calls on Windows.
