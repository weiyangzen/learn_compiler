# Research: sources/llvm-project/lldb/source/Initialization/SystemInitializerCommon.cpp

## Purpose
Implements common LLDB system initialization and termination shared across tools, including logging, diagnostics, filesystem, host info, sockets, target support, and process log channels.

## Important APIs/Data Structures
Defines `SystemInitializerCommon::Initialize` and `Terminate`. It coordinates `LLDBLogChannel`, `Diagnostics`, `FileSystem`, `HostInfo`, `Socket`, `ProcessGDBRemoteLog`, POSIX `ProcessPOSIXLog`, Windows `ProcessWindowsLog`, and `LLDB_SCOPED_TIMER`.

## Control Flow
On Windows, `Initialize` optionally disables crash dialogs and redirects CRT report modes when `LLDB_DISABLE_CRASH_DIALOG=true`. It initializes logging, diagnostics, filesystem, host info, sockets, then process log channels. `Terminate` reverses process log setup, terminates sockets and host info, disables all log channels, and terminates filesystem, diagnostics, and LLDB log channel support.

## Dependencies
Depends on LLDB host, socket, diagnostics, statistics/timer/log utilities, version support, process plugin log headers, and LLVM target support. Windows builds depend on Win32 error-mode and CRT debug report APIs.

## Integration Points
This is the central setup/teardown sequence used by `SystemLifetimeManager` and LLDB frontends before using host, target, and plugin services.

## Risks
Initialization order matters: sockets depend on host/platform setup, and termination must avoid leaving log channels enabled after subsystems are gone. Windows crash-dialog suppression changes process-global behavior. If `Socket::Initialize` fails, earlier initialized subsystems are not automatically unwound in this function.

## Test/Build Signals
Tests should cover repeated lifecycle through `SystemLifetimeManager`, socket initialization failure handling, log channel availability, and Windows crash-dialog environment behavior. Build signals include platform-specific process log headers and linked plugin targets.
