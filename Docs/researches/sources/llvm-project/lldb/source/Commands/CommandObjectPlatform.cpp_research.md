# Research: sources/llvm-project/lldb/source/Commands/CommandObjectPlatform.cpp

## Purpose

`CommandObjectPlatform.cpp` implements LLDB's `platform` command family. It manages selected platforms, remote connections, remote file operations, process launch/query/attach operations, shell execution, and target installation.

## Important APIs and Data Structures

- Top-level command: `CommandObjectPlatform`, a `CommandObjectMultiword`.
- Permission support: `ParsePermissionString()` and `OptionPermissions`.
- Platform lifecycle commands: `select`, `list`, `status`, `connect`, `disconnect`, and `settings`.
- File commands: `mkdir`, nested `platform file open/close/read/write`, `file-exists`, `get-file`, `get-permissions`, `get-size`, and `put-file`.
- Process commands: nested `platform process attach/launch/info/list`.
- Shell/install commands: `CommandObjectPlatformShell` and `CommandObjectPlatformInstall`.
- Option groups include `OptionGroupPlatform`, `OptionGroupFile`, `CommandOptionsProcessLaunch`, `CommandOptionsProcessAttach`, `OptionGroupPythonClassWithDict`, and generated platform option tables.

## Control Flow

`platform select` completes platform plugin names, creates a platform through `OptionGroupPlatform`, selects it in the debugger platform list, and prints status. `platform list` prints the host platform and registered platform plugins. `platform status` prefers the current target's platform and falls back to the selected platform. `connect` calls `Platform::ConnectRemote()` and then connects waiting processes; `disconnect` validates connection state and calls `DisconnectRemote()`. `settings` currently applies the platform working directory option.

Remote file commands consistently fetch the selected platform and call platform file APIs. `mkdir` and file open use parsed permissions. The nested `platform file` command exposes low-level remote descriptor operations. Transfer and metadata commands wrap `GetFile()`, `PutFile()`, `GetFileSize()`, `GetFilePermissions()`, and `GetFileExists()`, with local/remote completion where appropriate.

`platform process launch` builds `ProcessLaunchInfo` from the target executable, target run arguments, command arguments, and optional scripted-process metadata. It calls `Platform::DebugProcess()`, waits for the first stop, restores process events, rebroadcasts stop-at-entry events when asynchronous execution requires it, or resumes the process. `process list` builds a `ProcessInstanceInfoMatch` from options, then queries by pid or `FindProcesses()`. `process info` prints detailed info for each pid when connected. `process attach` builds attach info, applies optional scripted-process metadata, and calls `Platform::Attach()`.

`platform shell` is raw-input based. It parses command options from the raw line, chooses the host platform when requested or the selected platform otherwise, runs `RunShellCommand()`, prints output/status/signal information, and reports errors. `target-install` resolves a local source, validates existence, and calls `Platform::Install()`.

## Dependencies

This file depends on debugger platform lists, `Platform`, `PluginManager`, process launch/attach option classes, command completion callbacks, filesystem abstractions, remote file APIs, process-instance metadata, scripted-process metadata, shell execution status, and generated option tables for permissions, file read/write, process list/attach, and shell.

## Integration Points

The command family is the user-facing control surface for platform plugins. It integrates plugin discovery, selected-platform state, target platform fallback, remote filesystem services, process control, scripted process support, shell execution, and installation workflows. It also exposes completion hooks for platform names, local paths, and remote paths.

## Risks

Many commands assume a selected platform and must report cleanly when none exists. Process launch is stateful and sensitive to synchronous/asynchronous interpreter mode, stop-at-entry flags, event hijacking, and process resume behavior. Remote file APIs can return partial results or sentinel values such as `UINT64_MAX`. Permission parsing currently maps a nine-character string into permission bits without validating each character beyond position checks, so invalid characters that are not expected letters effectively clear bits. Raw shell parsing must distinguish aliases from `platform shell` syntax and avoid treating an empty raw command as executable input.

## Test/Build Signals

Build signals include successful generated option-table inclusion and linkage with platform/process option classes. Behavioral signals include platform selection/status/listing, connection/disconnection, remote working directory changes, remote mkdir/file descriptor read-write flows, file transfer and metadata queries, process launch with target executable and explicit arguments, process listing filters, process info for connected platforms, scripted launch/attach metadata, shell command timeout/interpreter/host-platform options, and target installation error handling.
