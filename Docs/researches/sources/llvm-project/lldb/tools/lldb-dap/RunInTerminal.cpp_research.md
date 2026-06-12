# Research: sources/llvm-project/lldb/tools/lldb-dap/RunInTerminal.cpp

## Purpose

`RunInTerminal.cpp` implements the FIFO or named-pipe communication protocol between lldb-dap and the helper process used for DAP `runInTerminal` launches. The channel exchanges the launcher PID, launcher errors, and an acknowledgement that the debug adapter attached.

## Important APIs and Data Structures

- `RunInTerminalMessage` is the abstract base with a `kind` tag and JSON serialization.
- `RunInTerminalMessagePid`, `RunInTerminalMessageError`, and `RunInTerminalMessageDidAttach` are the concrete message types.
- `ParseJSONMessage` converts JSON objects into message objects.
- `GetNextMessage` reads framed JSON from `FifoFileIO` with a timeout.
- `RunInTerminalLauncherCommChannel` is used by the launcher to send PID or error and wait for attach acknowledgement.
- `RunInTerminalDebugAdapterCommChannel` is used by the adapter to read the launcher PID or error and notify attach asynchronously.
- `CreateRunInTerminalCommFile` creates a platform-specific FIFO or Windows named pipe.

## Control Flow

The launcher opens the communication file, calls `NotifyPid`, and waits for `didAttach`. The adapter opens the same channel, calls `GetLauncherPid` with a 20 second timeout, attaches to that PID, and calls `NotifyDidAttach` on a background task. If the launcher fails, it calls `NotifyError`, and the adapter reads the error with a shorter timeout. Unexpected message kinds are converted into LLVM errors.

## Dependencies

The file depends on `RunInTerminal.h`, `JSONUtils.h`, `FifoFiles` through the header, LLDB process/error types, LLVM JSON, filesystem, error, and string utilities, plus platform APIs for `getpid` on POSIX and `GetCurrentProcessId` on Windows.

## Integration Points

This file supports DAP launch configurations that request running the debuggee in an external or integrated terminal. It integrates with `FifoFileIO` for JSON transport, LLDB attach logic through the exchanged PID, and client-visible launch failures through propagated error strings.

## Risks

There is a protocol-key mismatch in this file: `RunInTerminalMessageError::ToJSON` emits the error text under `"value"`, while `ParseJSONMessage` expects `"error"`. That can cause launcher errors to become generic malformed-message failures instead of preserving the original error. Timeouts are fixed and may be brittle on slow systems. `NotifyDidAttach` captures `this` in an async task, so the channel object must outlive the future. PID conversion uses `int64_t` JSON storage and assumes the platform PID fits.

## Test and Build Signals

Signals include successful `runInTerminal` launches, adapter attach acknowledgement reaching the launcher, correct timeout/error propagation when the launcher fails, clean FIFO or named-pipe creation on each platform, and tests that exercise both PID and error message paths.
