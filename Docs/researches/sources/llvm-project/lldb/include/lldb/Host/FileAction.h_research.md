# Research: sources/llvm-project/lldb/include/lldb/Host/FileAction.h

## Purpose
Declares a small value object describing file-descriptor actions to apply during process launch.

## Important APIs/Data Structures
`FileAction` with `Action` enum values for none/close/duplicate/open. Methods include `Close`, `Duplicate`, `Open`, accessors for action/fds/read/write/file spec, and `Dump`.

## Control Flow
A launcher builds `FileAction` instances for each desired fd transformation. During launch, actions are interpreted to close, dup, or open descriptors in the child process.

## Dependencies
Uses `FileSpec`, strings, and `Stream` via declarations.

## Integration Points
Embedded in `ProcessLaunchInfo` and consumed by platform process launchers for stdio and arbitrary fd redirection.

## Risks
Invalid fd values or conflicting actions for the same fd can produce broken child stdio. Open actions must preserve intended read/write flags and file paths.

## Test/Build Signals
Tests should cover close/dup/open construction, accessor values, dump output, and process-launch redirection results.
