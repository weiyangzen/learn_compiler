# Research: sources/llvm-project/lldb/source/Host/windows/HostInfoWindows.cpp

## Purpose
Provides Windows host information for LLDB, including COM initialization, OS version/build strings, page size, hostname, program path, default shell, environment variables, and a placeholder user/group resolver.

## Important APIs/Data Structures
Important methods are `Initialize`, `Terminate`, `GetPageSize`, `GetOSVersion`, `GetOSBuildString`, `GetOSKernelDescription`, `GetHostname`, `GetProgramFileSpec`, `GetDefaultShell`, `GetEnvironmentVar`, and `GetUserIDResolver`. `WindowsUserIDResolver` currently returns no names.

## Control Flow
Initialization calls `CoInitializeEx` before `HostInfoBase::Initialize`; termination reverses that with `CoUninitialize`. OS version uses `GetVersionEx` despite deprecation warnings. Program path is lazily cached from `GetModuleFileNameW`. Default shell prefers `ComSpec`, falling back to `C:\Windows\system32\cmd.exe`. Environment variables are converted from UTF-8 names to wide strings and back.

## Dependencies
Uses Windows COM, system info, hostname, module path, and environment APIs; LLDB `HostInfoBase`, `FileSpec`, `UserIDResolver`; LLVM UTF, path, threading, and `ManagedStatic`.

## Integration Points
Feeds LLDB initialization, support path discovery, launch shell defaults, diagnostics, and host metadata queries on Windows.

## Risks
`GetVersionEx` can report compatibility-limited versions depending on manifesting. User and group names are intentionally unavailable. COM initialization assumes multithreaded mode and may interact with prior COM state in embedding applications.

## Test/Build Signals
Tests should cover program path caching, shell selection from `ComSpec`, UTF environment lookup, hostname conversion, and lifecycle init/terminate. Build signals are Windows SDK COM/system APIs and deprecation handling.
