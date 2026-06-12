# Research: sources/gcc/libgo/go/runtime/testdata/testwinlibsignal/main.c

## Purpose
This Windows executable validates control-signal handling order between a host program and a Go-based DLL. It sets its own `CTRL_BREAK_EVENT` handler, loads the DLL afterward so the DLL handler registers later in the chain, then waits to confirm a control-break signal reaches the process correctly.

## Important APIs/Data Structures
- Global `HANDLE waitForCtrlBreakEvent`
- Console handler `CtrlHandler(DWORD fdwCtrlType)`
- `main(void)` which sets up the event, console handler, DLL loading, and wait loop
- Windows APIs: `CreateEvent`, `SetEvent`, `SetConsoleCtrlHandler`, `LoadLibrary`, `GetProcAddress`, `WaitForSingleObject`

## Control Flow
`main` creates a manual-reset event, registers `CtrlHandler`, loads `dummy.dll`, invokes its `Dummy` function to ensure Go runtime initialization completes, prints `ready`, then waits up to five seconds for `CtrlHandler` to receive `CTRL_BREAK_EVENT` and signal the event. It emits explicit error messages for each setup failure or missing signal.

## Dependencies
- `<windows.h>`, `<stdio.h>`
- A `dummy.dll` providing exported function `Dummy` returning `42`
- Go/cgo runtime initialization semantics, referenced in the comment about `_cgo_wait_runtime_init_done`

## Integration Points
- The host process and loaded DLL both register control handlers, so the test exercises handler ordering across module boundaries.
- Dynamic lookup of `Dummy` decouples the test from static import libraries.
- Calling `Dummy` before waiting ensures the DLL’s Go runtime is fully initialized before signal delivery.

## Risks
- The test is timing-sensitive because it waits only five seconds for the signal.
- It depends on the DLL being present in loadable search paths with the exact exported symbol.
- Handler ordering assumptions are Windows-specific and central to the expected result.

## Test/Build Signals
- The inline comments describe the required registration order and why the DLL must load after `SetConsoleCtrlHandler`.
- Explicit `ready` output is a synchronization signal for an external test driver to know when to send `CTRL_BREAK_EVENT`.
