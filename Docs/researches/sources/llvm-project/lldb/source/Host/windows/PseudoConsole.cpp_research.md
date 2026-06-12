# Research: sources/llvm-project/lldb/source/Host/windows/PseudoConsole.cpp

## Purpose
Implements Windows pseudoterminal support for LLDB, including dynamic ConPTY discovery, ConPTY creation, anonymous pipe fallback mode, overlapped pipe pairs, and cleanup.

## Important APIs/Data Structures
Important pieces are the `Kernel32` loader for `CreatePseudoConsole`/`ClosePseudoConsole`, `PseudoConsole::CreateOverlappedPipePair`, destructor, `OpenPseudoConsole`, `IsConnected`, `Close`, `ClosePseudoConsolePipes`, `CloseAnonymousPipes`, and `OpenAnonymousPipes`. State includes ConPTY handles, input/output pipe handles, child pipe handles, mode, mutex, condition variable, and stopping flag.

## Control Flow
The static loader obtains ConPTY function pointers from `kernel32.dll`. `OpenPseudoConsole` creates overlapped output and input pipes, determines console size/cursor position when possible, calls `CreatePseudoConsole` with cursor inheritance, stores handles, and writes a cursor-position response to satisfy the ConPTY query. `OpenAnonymousPipes` creates inheritable child stdin/stdout handles for fallback pipe mode. `Close` marks stopping, closes the pseudoconsole handle, clears stopping, and notifies waiters; destructors close all pipe handles.

## Dependencies
Depends on Win32 console, pipe, module, and handle APIs, LLDB logging, LLVM error types, and `PseudoConsole` header definitions.

## Integration Points
Used by `ProcessLauncherWindows` to attach inferiors to ConPTY or pipe PTY mode, and by `ConnectionConPTY` to read pseudoterminal output.

## Risks
ConPTY availability is runtime-detected and can be absent. Cursor inheritance requires responding to `ESC[6n`; failure can affect prompt/screen behavior. Handle inheritance must be correct for child pipes. Closing while reads are active relies on stopping state and condition-variable coordination with `ConnectionConPTY`.

## Test/Build Signals
Tests should cover ConPTY-available and unavailable paths, anonymous pipe mode, handle cleanup, cursor query response behavior, and launch integration. Build signals are Windows SDK ConPTY constants and dynamic function pointer declarations.
