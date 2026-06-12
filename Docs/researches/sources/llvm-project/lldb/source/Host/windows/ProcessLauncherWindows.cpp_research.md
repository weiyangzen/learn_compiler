# Research: sources/llvm-project/lldb/source/Host/windows/ProcessLauncherWindows.cpp

## Purpose
Launches Windows inferior processes for LLDB using `CreateProcessW`, handling command-line flattening, Unicode environment blocks, stdio redirection, handle inheritance, debug flags, console behavior, and ConPTY/pipe pseudoterminal modes.

## Important APIs/Data Structures
Important helpers are `CreateEnvironmentBufferW`, `GetFlattenedWindowsCommandStringW`, `ProcThreadAttributeList`, `ProcessLauncherWindows::LaunchProcess`, `GetInheritedHandles`, and `GetStdioHandle`. State is passed through `ProcessLaunchInfo`, `STARTUPINFOEXW`, `PROC_THREAD_ATTRIBUTE_HANDLE_LIST`, and optional `PseudoConsole`.

## Control Flow
`LaunchProcess` prepares startup info and stdio handles, creates an attribute list, configures ConPTY or pipe PTY mode when requested, otherwise builds a unique inherited-handle list. It sets console/debug flags, creates a sorted UTF-16 environment block, flattens arguments using LLVM Windows quoting, converts executable and cwd, then calls `CreateProcessW`. On success it closes the thread handle, keeps the process handle for `HostProcess`, and closes anonymous PTY child pipes in pipe mode.

## Dependencies
Depends on LLDB `ProcessLaunchInfo`, `HostProcess`, `PseudoConsole`, `WindowsFileAction`, LLVM UTF/program/Windows error helpers, and Win32 process/thread attribute APIs.

## Integration Points
Primary Windows process launcher used by local debugging and platform launch paths. It integrates with file actions, pseudoconsole setup, inherited handle policy, and `HostProcessWindows`.

## Risks
Handle inheritance must be exact; incorrect lists can leak handles or break stdio. `CreateProcessW` mutates command-line buffers, so writable storage is required. ConPTY requires extended startup attributes and OS support. 32-bit LLDB debugging 64-bit inferiors can fail with unsupported request errors. Environment sorting must remain case-insensitive per Windows expectations.

## Test/Build Signals
Tests should cover argument quoting, environment block ordering, stdio redirection, duplicate stderr actions, ConPTY and pipe PTY launches, debug flag launches, hidden-console env var behavior, and failed executable diagnostics. Build signals include `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE` and extended startup info APIs.
