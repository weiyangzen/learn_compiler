# Research: sources/llvm-project/lldb/source/Host/freebsd/Host.cpp

## Purpose
Implements FreeBSD-specific host process discovery and process metadata lookup for LLDB.

## Important APIs/Data Structures
- `Host::FindProcessesImpl` enumerates process table entries and fills `ProcessInstanceInfoList`.
- `Host::GetProcessInfo` populates one `ProcessInstanceInfo` by pid.
- Static helpers read arguments, executable path, architecture, user/group, and parent pid from FreeBSD sysctl/proc data.
- `Host::ShellExpandArguments` is explicitly unimplemented.

## Control Flow
The file queries FreeBSD process information through `sysctl` and kernel process structures. Enumeration skips LLDB itself, pid zero/kernel-like entries, zombies, exiting/traced processes, and non-matching users unless all-users or root behavior applies. For candidates it fills identity fields first, then obtains executable/argument/architecture details before applying `ProcessInstanceInfoMatch`.

## Dependencies
Uses FreeBSD system headers (`sysctl`, `kinfo_proc`, `ptrace`, `exec`, `user`), LLDB `Host`, `HostInfo`, `FileSystem`, `ProcessInfo`, `DataExtractor`, and LLVM ELF/host target parsing.

## Integration Points
This is the platform backend for `platform process list`, attach-by-name matching, and single-process metadata on FreeBSD. It shares the POSIX host API contract with Linux/NetBSD/OpenBSD implementations.

## Risks
Kernel structure layouts and sysctl names are OS-version sensitive. Argument and executable extraction can fail for permission or race reasons as processes exit. Shell argument expansion is unavailable on this platform path.

## Test/Build Signals
FreeBSD builds should compile this file only for that target. Runtime tests should verify process listing filters, same-user versus all-user matching, `GetProcessInfo`, ELF architecture detection, and clear unimplemented status for shell expansion.
