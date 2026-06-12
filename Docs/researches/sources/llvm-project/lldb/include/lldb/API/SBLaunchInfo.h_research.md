# Research: sources/llvm-project/lldb/include/lldb/API/SBLaunchInfo.h

## Purpose
`SBLaunchInfo` describes how LLDB should launch a process. It carries argv, environment, executable path, working directory, launch flags, listeners, file actions, user/group IDs, shell settings, detach behavior, and scripted-process metadata.

## Important APIs/Data Structures
Important methods include `SetArguments`, `SetEnvironmentEntries`, `SetEnvironment`, `GetEnvironment`, `SetExecutableFile`, `SetWorkingDirectory`, `SetLaunchFlags`, `SetProcessPluginName`, `SetShell`, `SetResumeCount`, file-action helpers, listener setters, `SetLaunchEventData`, `SetDetachOnError`, and scripted process dictionary/class APIs. It wraps `lldb_private::SBLaunchInfoImpl`.

## Control Flow
Clients construct from argv, set launch options, then pass it to `SBTarget::Launch` or `SBPlatform::Launch`. Friend internals access `ref()`/`set_ref()` to convert to private launch state.

## Dependencies
Includes `SBDefines.h`; uses `SBFileSpec`, `SBListener`, `SBEnvironment`, `SBStructuredData`, platform/target friends, and process launch types.

## Integration Points
Central to target launching, remote platform launching, process plugin selection, IO redirection, and scripted process support.

## Risks
The API carries many platform-sensitive options. Argument/env ownership, shell expansion, file-action ordering, and listener selection can change process behavior substantially.

## Test/Build Signals
Tests should cover argv/env round-trips, file redirection actions, shell launch choices, scripted-process metadata, UID/GID validity flags, and launch through both target and platform paths.
