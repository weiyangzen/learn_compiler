# Research: sources/llvm-project/lldb/include/lldb/Host/windows/WindowsFileAction.h

## Purpose
Extends LLDB file actions with Windows `HANDLE` support for process launch.

## Important APIs and Data Structures
`WindowsFileAction` derives from `FileAction`, adds direct handle and argument-handle storage, supports handle duplication/open actions, and provides `GetHandle` and `GetActionArgumentHandle`.

## Control Flow
Launch setup converts generic file actions to Windows actions, stores explicit handles or file specs, and the process launcher uses them to populate stdio and inherited handle state.

## Dependencies
Depends on `FileAction`, LLDB file/pipe typedefs, `FileSpec`, and Windows `HANDLE` semantics.

## Integration Points
Integrates command/API launch redirection with Windows `CreateProcessW` handle inheritance.

## Risks
The main risk is mismatching CRT fds and Win32 handles or inheriting the wrong handle into the child. Defaults must map stdin/stdout/stderr correctly.

## Test/Build Signals
Signals include Windows process launch file-action tests and stdio redirection coverage.
