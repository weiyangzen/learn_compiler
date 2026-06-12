# Research: sources/llvm-project/lldb/source/Host/windows/WindowsFileAction.cpp

## Purpose
Implements Windows-specific file action helpers that extend LLDB launch file actions with Win32 `HANDLE` information for process creation.

## Important APIs/Data Structures
Important methods are `Duplicate`, `Open`, `GetHandle`, and `GetActionArgumentHandle`. State includes inherited base file action fields plus `m_handle` and `m_arg_handle`.

## Control Flow
`Duplicate` resets the action and records source/destination handles when both are valid. `Open` records an open action, requested file spec, and POSIX-style flags derived from read/write booleans. `GetHandle` returns the explicit handle if present or maps stdin/stdout/stderr fds to standard handles. `GetActionArgumentHandle` returns the stored duplicate target handle.

## Dependencies
Depends on `WindowsFileAction`, LLDB `FileSpec`, POSIX fd constants from `PosixApi`, and Win32 standard-handle APIs.

## Integration Points
Used by `ProcessLauncherWindows` to build stdio handles and inherited handle lists for `CreateProcessW`.

## Risks
Invalid handles reset or reject actions, so callers must validate handle creation first. POSIX-style flags are stored even though process creation ultimately uses Win32 handles, requiring consistent interpretation across launch code. Standard-handle fallback can return invalid handles if the parent process has no console/redirected handle.

## Test/Build Signals
Tests should cover duplicate/open setup, invalid handle rejection, stdio fallback mapping, and inherited handle integration. Build signals are Windows handle APIs and fd constant compatibility.
