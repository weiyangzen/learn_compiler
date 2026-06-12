# Research: sources/llvm-project/lldb/source/Host/aix/Host.cpp

## Purpose

`Host/aix/Host.cpp` implements AIX-specific host process discovery and process information for LLDB. It reads AIX `/proc` files, extracts process identity and status, determines executable architecture from XCOFF, and provides AIX implementations of `Host::FindProcessesImpl()` and `Host::GetProcessInfo()`.

## Important APIs and Data Structures

- `ProcessState` is a local enum used to classify AIX process status values.
- `GetStatusInfo()` reads `/proc/<pid>/status` and fills zombie state plus user/system/cumulative times.
- `GetExePathAndIds()` reads `/proc/<pid>/psinfo`, extracts the executable path and user/group/session IDs, and sets architecture.
- `GetXCOFFProcessCPUType()` opens the executable as an LLVM object file and distinguishes 32-bit from 64-bit XCOFF.
- Public entry points are `Host::FindProcessesImpl()`, `Host::GetProcessInfo()`, and the placeholder `Host::ShellExpandArguments()`.

## Control Flow

Process lookup builds `ProcessInstanceInfo` by clearing it, setting the PID, reading psinfo for executable/IDs/architecture, and reading status for state and CPU times. `FindProcessesImpl()` scans numeric entries under `/proc`, skips the current process, skips unreadable or incomplete processes, filters zombies and stopped/traced processes, applies user filtering unless matching all users or running as root, then applies the caller's `ProcessInstanceInfoMatch`. `GetProcessInfo()` performs the same per-process collection for one PID. `ShellExpandArguments()` currently returns an unimplemented status.

## Dependencies

The file depends on AIX `<sys/proc.h>` and `<sys/procfs.h>` structures (`psinfo`, `pstatus`, `pr_timestruc64_t`), directory scanning, `getProcFile()` from AIX support, LLVM `MemoryBuffer`, LLVM XCOFF object parsing, `HostInfo` architecture queries, `ProcessInfo`, `Status`, and host logging.

## Integration Points

The source is included in `lldbHost` only on AIX by `Host/CMakeLists.txt`. It backs LLDB commands and APIs that list processes, attach by process info, inspect process identity, or display host process metadata. Architecture detection feeds target/process matching and attach behavior.

## Risks

`pr_psargs` is used as the executable path; if AIX psinfo contains command arguments or a truncated path, architecture detection can fail. Processes can exit or change while `/proc` files are being read. The code skips stopped/traced processes in enumeration, which may affect attach discovery expectations. Shell argument expansion is explicitly not implemented on AIX.

## Test/Build Signals

Build signals include successful AIX compilation with `_ALL_SOURCE`, procfs headers, and LLVM XCOFF support. Runtime signals include `platform process list`, attach discovery by name/user, `Host::GetProcessInfo()` for live and exited PIDs, correct 32-bit/64-bit architecture reporting for XCOFF executables, zombie filtering, and expected diagnostics for shell expansion.
