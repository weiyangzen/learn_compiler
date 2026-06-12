# Research: sources/llvm-project/lldb/unittests/Host/FileActionTest.cpp

## Purpose
This file tests `FileAction::Open` state and flag selection for process launch file actions.

## Important APIs/Data Structures
The tests use `FileAction`, `FileSpec`, and POSIX open flags such as `O_NOCTTY`, `O_CREAT`, `O_RDWR`, `O_RDONLY`, `O_WRONLY`, and `O_TRUNC`. Windows includes LLDB's POSIX API shim.

## Control Flow
`Open` checks that an open action records action type and file spec. `OpenReadWrite`, `OpenReadOnly`, and `OpenWriteOnly` call `Open` with different read/write booleans and assert the resulting action argument contains or excludes the expected open-mode bits.

## Dependencies
The file depends on `lldb/Host/FileAction.h`, `<fcntl.h>`, optional Windows POSIX API compatibility, and GoogleTest.

## Integration Points
`FileAction` is used by `ProcessLaunchInfo` to configure child-process stdin/stdout/stderr and file descriptor redirection. Correct flags are necessary for launch behavior across platforms.

## Risks
Flag semantics differ on Windows, so one read-only assertion is excluded under `_WIN32`. The tests inspect bitmasks directly and can fail if implementation changes to equivalent but differently encoded flags.

## Test/Build Signals
Passing tests indicate launch file-open actions record file specs and choose read/write/create/truncate mode flags consistently.
