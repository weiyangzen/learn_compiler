# Research: sources/llvm-project/lldb/source/Host/common/FileAction.cpp

## Purpose
`FileAction.cpp` implements the small value object LLDB uses to describe file descriptor changes for launched processes. Actions can open a file on a target descriptor, close a descriptor, duplicate one descriptor to another, or represent no action.

## Important APIs and Data Structures
The primary type is `FileAction`. Its mutable fields include an action enum, a descriptor `m_fd`, an argument `m_arg`, and a `FileSpec`. Public methods are `Open`, `Close`, `Duplicate`, `GetFileSpec`, and `Dump`.

## Control Flow
`Open` validates that at least one of read or write is requested, the target fd is non-negative, and the path is non-empty. It then sets POSIX-style flags: read/write opens use `O_NOCTTY | O_CREAT | O_RDWR`, read-only uses `O_NOCTTY | O_RDONLY`, and write-only uses `O_NOCTTY | O_CREAT | O_WRONLY | O_TRUNC`. `Close` and `Duplicate` reset the object first, then populate action-specific fields only for valid descriptors. Invalid inputs leave a reset no-action object. `Dump` renders a human-readable description to a `Stream`.

## Dependencies
This file depends on `lldb/Host/FileAction.h`, `lldb/Host/PosixApi.h` for open flags, `FileSpec`, and `Stream`.

## Integration Points
`ProcessLaunchInfo` creates `FileAction` instances for stdin/stdout/stderr redirection, suppression through `/dev/null`, and descriptor duplication. Platform process launchers consume these actions when configuring the child process before exec or equivalent platform launch.

## Risks
Write-only opens always truncate, while read/write opens create but do not truncate; callers must choose accurately. The class stores POSIX flags even though process launching is platform-specific, so Windows support uses separate action types elsewhere. Invalid actions silently reset state and return false, which can hide caller mistakes if return values are ignored.

## Test/Build Signals
Tests should cover valid and invalid open/close/duplicate creation, exact flag selection for read/write combinations, and `Dump` output for diagnostics. Build depends on POSIX-compatible flag definitions through LLDB's `PosixApi`.
