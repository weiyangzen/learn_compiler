# Research: sources/llvm-project/lldb/tools/debugserver/source/DNB.cpp

## Purpose

`DNB.cpp` implements the Debug Nub API declared in `DNB.h`. It owns the process-handle map, launches and attaches inferiors, reaps child processes, and forwards most process/thread/memory/register/breakpoint/shared-library operations to `MachProcess`, `MachTask`, and architecture plugins.

## Important APIs and Data Structures

- `MachProcessSP`, `ProcessMap`, `GetProcessMap`, `AddProcessToMap`, and `GetProcessSP` manage pid-to-process object lookup.
- Launch/attach functions include `DNBProcessLaunch`, `DNBProcessAttach`, `DNBProcessAttachByName`, and `DNBProcessAttachWait`.
- Reaping helpers include `waitpid_thread`, `spawn_waitpid_thread`, and optional kqueue-based variants.
- Facade functions cover process control, events, memory, profiling, thread/register access, breakpoints/watchpoints, shared libraries, dyld notifications, path resolution, architecture selection, and address masking.
- Utility helpers include `DNBGetAllInfos`, `GetAllInfosMatchingName`, `DNBStateAsString`, `DNBDebugserverIsTranslated`, `DNBFixAddress`, `DNBDyldNotificationFunctionAddr`, and `DNBGetBinariesLoadedInfo`.

## Control Flow

Launch validates the executable path, creates a `MachProcess`, calls `LaunchForDebug`, starts a reaper thread, obtains the task port, and adds the process to the global map. Attach optionally hands translated Rosetta processes off to the Rosetta debugserver, rejects running under translation, attaches with `MachProcess::AttachForDebug`, starts the reaper, then waits for stopped or crashed state events.

Most exported APIs first look up the `MachProcessSP` by pid and then delegate to a method on `MachProcess`, `MachTask`, or the thread list. Resume constructs `DNBThreadResumeActions`, defaulting all unspecified threads to run when no actions are supplied and to stopped when partial actions are supplied. Initialization registers the host architecture plugin, and architecture selection maps string names to Mach CPU/subtype pairs.

## Dependencies

This file depends on Darwin process APIs (`sysctl`, `proc_pidpath`, waitpid, kqueue when enabled), LLDB debugserver classes (`MachProcess`, `MachTask`, `RNBContext`, `RNBRemote`, `DNBThreadResumeActions`, `DNBTimer`), architecture implementations, CoreFoundation wrappers, JSON support, and Mach CPU constants.

## Integration Points

`DNB.cpp` is the implementation boundary behind remote-protocol packet handling. It integrates with `RNBRemote` for debugger events, `MachProcess` for actual Darwin debugging operations, `DNBArchProtocol` for register metadata, and dyld/shared-cache helpers for library-load notifications.

## Risks

The global process map is lazily allocated and not consistently locked after creation, so concurrent access assumptions must stay narrow. Reaper threads set exit status asynchronously. The translated-process handoff uses `execl` and traps on failure. `DNBProcessMemoryReadInteger` masks 5- to 7-byte reads from the 32-bit union member, which is suspicious. Several helpers cache process-wide or host-wide state in statics, matching the one-process debugserver model but risky if that assumption changes.

## Test and Build Signals

Signals include successful debugserver launch/attach/detach/kill flows, attach-by-name and wait-for-attach behavior, correct handling of translated Rosetta processes, event wait/reset behavior, memory and register packet tests, breakpoint/watchpoint tests, dyld shared-library notifications, and architecture selection for x86_64, arm64, arm64e, arm64_32, and ARM variants.
