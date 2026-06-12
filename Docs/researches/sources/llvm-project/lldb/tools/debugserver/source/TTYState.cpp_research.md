# Research: sources/llvm-project/lldb/tools/debugserver/source/TTYState.cpp

## Purpose

`TTYState.cpp` captures and restores terminal file status flags, termios state, and optionally foreground process group, plus a two-slot state switcher.

## Important APIs and Data Structures

- `TTYState::GetTTYState` records fd, `F_GETFL` flags, `tcgetattr`, and optional `tcgetpgrp`.
- `TTYState::SetTTYState` restores flags, termios, and process group while temporarily ignoring `SIGTTOU`.
- `TTYStateSwitcher::GetState` and `SetState` manage two saved `TTYState` objects and current-state caching.

## Control Flow

Capture succeeds only for valid tty file descriptors. Restore applies saved file flags, terminal attributes, and process group if each was valid. The switcher ignores redundant switches to the already-current valid state and updates `m_currentState` only after successful restore.

## Dependencies

Depends on `fcntl`, `termios`, `unistd`, and signal handling for `SIGTTOU`.

## Integration Points

Used by debugserver terminal/stdio management so debugger and inferior can preserve and switch terminal modes without leaving the user terminal corrupted.

## Risks

Process-group restoration can affect job control; ignoring `SIGTTOU` is required but must be scoped correctly. `IsValid` requires fd, flags, and termios validity, so a state with only process group captured will not restore.

## Test and Build Signals

Build signals are POSIX terminal API availability. Runtime signals include correct restoration after inferior execution, no suspended debugserver from background `tcsetpgrp`, and stable behavior across two saved terminal states.
