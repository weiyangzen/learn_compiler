# Research: sources/llvm-project/lldb/source/Host/common/Terminal.cpp

## Purpose
Implements terminal capability and state manipulation for LLDB host code: termios snapshots, raw/canonical/echo modes, serial-line settings, process-group preservation, and Unicode support detection.

## Important APIs/Data Structures
- `Terminal::Data` stores `termios` when POSIX termios is enabled.
- `Terminal::GetData`/`SetData` wrap `tcgetattr` and `tcsetattr`.
- `SetEcho`, `SetCanonical`, `SetRaw`, `SetBaudRate`, `SetStopBits`, `SetParity`, `SetParityCheck`, and `SetHardwareFlowControl` mutate terminal settings.
- `TerminalState` stores fd flags, termios data, and optionally foreground process group for later restoration.

## Control Flow
Each setter first obtains current terminal data, toggles the relevant bit fields, then commits via `SetData`. `SetRaw` applies a raw-mode profile for input/output/control/local flags. Baud-rate conversion maps integer rates to platform constants. `TerminalState::Save` captures flags, termios, and optionally process group; `Restore` conditionally writes each captured value back.

## Dependencies
Uses `lldb/Host/Terminal.h`, `Config`, `PosixApi`, termios/fcntl/signal headers when available, and Windows headers for non-POSIX builds. LLVM `Expected`/`Error` communicates failures.

## Integration Points
Used by LLDB command-line IO, inferior terminal management, serial connections, and any host code that temporarily changes terminal mode. `TerminalState` is the RAII-style recovery mechanism.

## Risks
When termios is disabled, APIs return explicit unsupported errors. Serial configuration is platform-sensitive because baud constants and parity/flow-control flags vary. Failed restoration can leave user terminals in raw/no-echo mode, so error paths are high impact.

## Test/Build Signals
Builds should cover POSIX and non-termios configurations. Tests should validate mode toggles on a pty, state save/restore, unsupported errors on non-termios targets, and no stale process-group restoration when not saved.
