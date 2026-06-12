# Research: sources/llvm-project/lldb/source/Host/windows/Host.cpp

## Purpose
Implements Windows-specific `Host` functions for process enumeration, process metadata lookup, current thread access, kill, module lookup by address, shell argument expansion, environment capture, and system debug logging.

## Important APIs/Data Structures
Important helpers are `GetTripleForProcess`, `GetExecutableForProcess`, and `GetProcessExecutableAndTriple`. Public methods include `GetCurrentThread`, `Kill`, `GetSignalAsCString`, `GetModuleFileSpecForHostAddress`, `FindProcessesImpl`, `GetProcessInfo`, `StartMonitoringChildProcess`, `ShellExpandArguments`, `GetEnvironment`, and `SystemLog`.

## Control Flow
Process enumeration uses Toolhelp snapshots, opens each process with query permissions, fills `ProcessInstanceInfo`, then filters via `ProcessInstanceInfoMatch`. Executable triple detection opens PE files and reads the machine type. Shell expansion runs `lldb-argdumper.exe`, parses JSON `arguments`, and replaces launch args. Environment capture walks the wide environment block and skips hidden `=` entries. System logging prefixes severity and calls `OutputDebugStringA`.

## Dependencies
Depends on Windows Toolhelp, process, module, and environment APIs; LLDB `FileSystem`, `HostInfo`, `ProcessLaunchInfo`, `ProcessInfo`, `StructuredData`, and LLVM UTF conversion/triples.

## Integration Points
Used by the Windows platform layer, process lists, attach UI, launch preparation, support executable discovery, and debugger diagnostics.

## Risks
Many process queries can fail due to permissions, and the code intentionally degrades to partial executable names. PE parsing is minimal and only maps selected machine types. `StartMonitoringChildProcess` is a stub returning an empty `HostThread`; monitoring is handled by `HostProcessWindows`. Shell expansion depends on `lldb-argdumper.exe` existence and JSON schema.

## Test/Build Signals
Tests should cover process enumeration filters, PE triple mapping, module path lookup, shell expansion success/failure, environment conversion, and debug-log emission. Build signals include Toolhelp, QueryFullProcessImageNameW, and Windows SDK UTF conversion support.
