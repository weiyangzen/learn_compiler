# Research: sources/llvm-project/lldb/tools/lldb-dap/RunInTerminal.h

## Purpose

`RunInTerminal.h` declares the message model and communication-channel API used by lldb-dap and its launcher helper during `runInTerminal` workflows. It abstracts the shared FIFO file and exposes separate launcher-side and debug-adapter-side operations.

## Important APIs and Data Structures

- `RunInTerminalMessageKind` distinguishes PID, error, and did-attach messages.
- `RunInTerminalMessage` defines the common kind tag, virtual `ToJSON`, and downcast helpers.
- `RunInTerminalMessagePid`, `RunInTerminalMessageError`, and `RunInTerminalMessageDidAttach` carry the concrete payloads.
- `RunInTerminalLauncherCommChannel` supports `WaitUntilDebugAdapterAttaches`, `NotifyPid`, and `NotifyError`.
- `RunInTerminalDebugAdapterCommChannel` supports async `NotifyDidAttach`, `GetLauncherPid`, and `GetLauncherError`.
- `CreateRunInTerminalCommFile` creates the shared communication endpoint.

## Control Flow

The declared flow is a two-party handshake. The launcher publishes its PID or an error through the channel. The adapter reads that PID, attaches to the launched process, then sends `didAttach`. The launcher waits for that acknowledgement before allowing the debuggee setup to continue or report failure.

## Dependencies

The header depends on `FifoFiles.h` for the file-backed JSON channel, `lldb/API/SBError.h` for cross-platform async error reporting, LLVM JSON through message serialization signatures, and standard future, memory, and string utilities.

## Integration Points

DAP launch handling uses this API when a client asks the adapter to run a program in a terminal. The launcher side is used by the helper executable path, while the adapter side is used by lldb-dap request-handling code that attaches to the spawned terminal process.

## Risks

The API has explicit timeout behavior, so callers must distinguish slow launchers from hard failures. The asynchronous `NotifyDidAttach` returns `std::future<lldb::SBError>` instead of `llvm::Error` for Windows compatibility, creating a different error type from the rest of the API. The downcast helpers rely on checking `kind` before use.

## Test and Build Signals

Build signals include successful compilation on POSIX and Windows, especially the future/SBError path. Runtime signals include receiving the correct launcher PID, propagating launcher errors, honoring attach timeouts, and completing `runInTerminal` launch tests without hanging.
