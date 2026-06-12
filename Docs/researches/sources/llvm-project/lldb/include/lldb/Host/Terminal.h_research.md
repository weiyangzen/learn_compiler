# Research: sources/llvm-project/lldb/include/lldb/Host/Terminal.h

## Purpose
Declares terminal configuration and saved-state management for host TTYs.

## Important APIs/Data Structures
`Terminal` with parity/parity-check enums, terminal detection, echo/canonical/raw/baud/stop-bit/parity/flow-control setters, Unicode support, data get/set, and nested/related `TerminalState` for save/restore of term flags, tty data, and process group.

## Control Flow
A terminal object wraps a file descriptor. Callers query whether it is a terminal, mutate settings, or save state in `TerminalState`; state restoration happens explicitly or on destruction of the saved state object.

## Dependencies
Uses LLDB private types and LLVM `Error`/`Expected`.

## Integration Points
Used by `File`, `SerialPort`, editline, process launch, and terminal control around inferior execution.

## Risks
Terminal settings are process-global for the TTY and must be restored after errors. Process group saving/restoration can fail depending on permissions/session state.

## Test/Build Signals
Tests should cover terminal detection, raw/echo/canonical toggles on a PTY, save/restore, invalid fd errors, and Unicode-support query behavior.
